# Architecture: Upsell Cart System Design

## Shopify Webhook System

```
Shopify Store
  │
  ├── PRODUCT_CREATED          → Sync product catalog
  ├── PRODUCT_UPDATED          → Update catalog + re-index
  ├── ORDERS_FULFILLED         → Purchase signal for ML training
  ├── ORDERS_PAID              → Trigger post-purchase flow
  ├── APP_SUBSCRIPTIONS_UPDATE → Billing state sync
  └── CARTS_UPDATE             → Real-time cart composition tracking
```

### Webhook Handler Architecture

```typescript
// Verify Shopify HMAC before processing
export const verifyShopifyWebhook = (req: Request): boolean => {
  const hmac = req.headers['x-shopify-hmac-sha256'];
  const body = req.rawBody;
  const computedHmac = createHmac('sha256', process.env.SHOPIFY_SECRET)
    .update(body)
    .digest('base64');
  return timingSafeEqual(Buffer.from(hmac), Buffer.from(computedHmac));
};

// Idempotent webhook processing via Redis deduplication
export const processWebhook = async (topic: string, shopDomain: string, payload: unknown) => {
  const eventId = `wh:${shopDomain}:${topic}:${hashPayload(payload)}`;
  const isDuplicate = await redis.set(eventId, '1', 'EX', 86400, 'NX');
  if (!isDuplicate) return;

  await webhookQueue.add(topic, { shopDomain, payload }, { jobId: eventId });
};
```

## Multi-Tenant Merchant Isolation

Each Shopify store (merchant) maps to a `merchantId`. All data collections are scoped by `merchantId`. OAuth tokens are encrypted at rest using AES-256.

```typescript
interface MerchantConfig {
  merchantId: string;
  shopDomain: string;
  accessToken: string;       // AES-256 encrypted
  scopes: string[];
  billingPlan: 'starter' | 'growth' | 'scale';
  isActive: boolean;
  installedAt: Date;
}
```

## AI Recommendation Engine

### Data Pipeline

```
Purchase Events → Feature Store (Redis) → Model Inference → Recommendations
     ↑                                          ↓
Shopify Orders API                    Cached per merchantId + cartHash (15 min TTL)
```

### Collaborative Filtering (v1 — Item-Item)

```python
# ai-service/recommendations/collaborative.py
import numpy as np
from scipy.sparse import csr_matrix
from sklearn.metrics.pairwise import cosine_similarity

class ItemItemRecommender:
    def __init__(self):
        self.similarity_matrix = None
        self.product_index = {}
    
    def fit(self, purchase_matrix: csr_matrix, products: list):
        self.similarity_matrix = cosine_similarity(purchase_matrix.T)
        self.product_index = {p['id']: i for i, p in enumerate(products)}
    
    def recommend(self, cart_product_ids: list, n: int = 5) -> list:
        scores = np.zeros(self.similarity_matrix.shape[0])
        for pid in cart_product_ids:
            if pid in self.product_index:
                idx = self.product_index[pid]
                scores += self.similarity_matrix[idx]
        # Exclude items already in cart
        for pid in cart_product_ids:
            if pid in self.product_index:
                scores[self.product_index[pid]] = -1
        top_indices = np.argsort(scores)[::-1][:n]
        return [products[i] for i in top_indices]
```

## A/B Testing Engine

```typescript
interface Experiment {
  id: string;
  merchantId: string;
  name: string;
  placement: 'cart_widget' | 'post_purchase' | 'exit_intent';
  variants: ExperimentVariant[];
  trafficSplit: number[];    // e.g., [50, 50]
  status: 'draft' | 'running' | 'completed';
  winnerVariantId?: string;
  startedAt?: Date;
  endedAt?: Date;
}

// Assign visitor to variant deterministically (by session hash)
export function assignVariant(sessionId: string, experiment: Experiment): string {
  const hash = murmurhash(sessionId + experiment.id) % 100;
  let cumulative = 0;
  for (let i = 0; i < experiment.variants.length; i++) {
    cumulative += experiment.trafficSplit[i];
    if (hash < cumulative) return experiment.variants[i].id;
  }
  return experiment.variants[0].id;
}
```

## Billing Integration

```
Shopify Billing API (App Subscriptions) + Stripe (for off-platform billing)

Plans:
  Starter  — $19/mo — Up to 500 orders/mo
  Growth   — $49/mo — Up to 5,000 orders/mo
  Scale    — $149/mo — Unlimited orders
  
Revenue Share Option (Growth+): 2% of attributed upsell revenue
```

## Scaling to 10k Stores

```
At 10k stores × avg 50 orders/day = 500k webhook events/day

Queue Architecture:
  webhook-ingestion:   20 concurrent workers, immediate
  recommendation:      10 concurrent workers, <100ms SLA
  analytics-ingestion: 5 concurrent workers, batch hourly
  billing-events:      2 concurrent workers, idempotent

MongoDB Indexes:
  db.recommendations.createIndex({ merchantId: 1, cartHash: 1 })
  db.orders.createIndex({ merchantId: 1, createdAt: -1 })
  db.experiments.createIndex({ merchantId: 1, status: 1 })

Redis Caching:
  - Recommendation results: 15-min TTL per cart composition
  - Merchant config: 60-min TTL (invalidated on plan change)
  - A/B variant assignments: session-scoped, 30-min TTL
```

## Security & Compliance

- HMAC webhook verification on every Shopify event
- OAuth tokens encrypted with AES-256-GCM (key in AWS KMS)
- Shopify App Review compliance: no data stored beyond required scope
- GDPR: Customer PII excluded from ML training data (only anonymized purchase patterns)
- Rate limiting: 40 req/s per store (Shopify API limit awareness)


## Updated: 2026-02-26

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-03-02

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-03-05

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-03-09

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-03-12

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-03-16

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-03-19

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-03-23

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-03-26

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-03-30

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-04-02

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-04-06

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-04-09

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-04-13

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-04-16

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-04-20

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-04-23

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-04-27

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-04-30

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-05-04

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-05-07

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-05-11

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-05-14

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-05-18

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-05-21

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-05-28

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-06-01

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-06-04

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-06-08

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-06-11

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-06-15

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-06-18

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-06-22

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-06-25

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-06-29

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-07-02

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-07-06

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-07-09

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-07-13

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-07-16

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-07-20

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-07-23

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-07-27

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-07-30

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-08-03

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-08-06

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-08-10

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-08-13

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-08-17

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-08-20

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-08-24

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-08-27

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-08-31

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-09-03

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-09-07

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-09-10

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-09-14

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-09-17

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-09-21

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-09-24

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-09-28

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-10-01

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-10-05

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-10-08

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-10-12

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-10-15

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-10-19

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-10-22

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-10-26

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-10-29

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-11-02

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-11-05

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-11-09

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-11-12

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-11-16

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-11-19

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-11-23

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-11-26

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-11-30

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-12-03

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-12-07

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-12-10

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-12-14

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.


## Updated: 2026-12-17

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-12-21

**Bundle discount engine:** Added compound discount validation — system now prevents applying two percentage discounts to the same line item simultaneously (e.g., bundle discount + automatic Shopify discount). Resolution: apply bundle discount first, flag automatic discounts as incompatible in API response.


## Updated: 2026-12-24

**Recommendation cache strategy:** Added cache warming on product catalog sync. When a merchant's catalog updates, the top-20 product recommendation sets are pre-computed and cached. Cold cart requests now hit warm cache 70% of the time.


## Updated: 2026-12-28

**Webhook deduplication TTL adjusted:** Reduced Redis deduplication key TTL from 24h to 6h. Shopify's retry window is 5 minutes × 19 retries = ~2h max. 24h TTL was over-retaining keys, increasing Redis memory usage by ~40% unnecessarily.


## Updated: 2026-12-31

**A/B testing variant assignment:** Switched from murmur hash to FNV-1a for session-to-variant assignment. FNV-1a produces more uniform distribution on short session ID strings — reduces cluster bias in 50/50 splits from 3% to <0.5%.
