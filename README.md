# PEAKYPARTS

Single-seller automotive parts shop. The seller ships each order. Currency EUR. Stripe Checkout in test mode during development.

## Catalogue contract

A manufacturer reference identifies a type of part. A unique item ID identifies the physical unit a customer can buy. Preserve original references and suffixes. Normalise spacing and punctuation for lookup only. Never merge inventory by reference.

Each unit has a stable URL, price in cents, photographs of that exact item, condition, disclosed defects, verified fitment notes, optional external listing ID and availability. No quantity selector. Never substitute another unit at checkout.

## Mobile journey

1. Home with prominent reference search and category links.
2. Results grouped by reference. Compare individual units by image, condition, defects and price. Keep unconfirmed compatibility explicit.
3. Item detail with actual photos, visible markings, price, shipping estimate and a fitment enquiry that includes the item ID.
4. Cart, delivery and hosted checkout. Show full costs before payment. Block unsupported destinations.
5. Confirmation, shipping and returns help, contact and policy pages. Private seller area to manage units, orders and tracking.

## Acceptance checks

- Three fictional units sharing a reference and priced at €75, €95 and €120 appear separately. Buying the middle unit leaves the other two available.
- Concurrent checkouts for one unit yield one reservation. Revalidate availability and price server-side. Reconcile expired sessions before releasing stock. Verify Stripe webhook signatures, handle retries idempotently and never mark paid from the return URL.
- Block direct checkout for shared eBay inventory until stock coordination and conflict handling are tested.
- Use synthetic data for previews. No live charges, production deployment, customer data, credentials or automatic publishing. No marketplace features in version one.
