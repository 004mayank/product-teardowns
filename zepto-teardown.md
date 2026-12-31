# Zepto - Product Teardown

**Version:** v1 - Initial teardown
**Changes from v0:** First version - core thesis, positioning, product model, core loops, activation funnel, user journeys, competitive analysis, key trade-offs, metrics framework, open questions
**Lens:** Product Manager - Scope: publicly observable product behaviour, UX patterns, and inferred business logic

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Core thesis, positioning, product model, core loops, activation funnel, user journeys, competitive analysis, key trade-offs, metrics framework, open questions |

---

## TL;DR

Zepto's thesis is that urban Indian households will pay for certainty of time rather than breadth of choice. Instead of a warehouse that ships tomorrow or a kirana that delivers when the boy is free, Zepto runs a dense network of small dark stores, each holding a few thousand of the most-bought items within roughly two to three kilometres of the customer, and promises delivery in about 10 minutes. The product is less a shopping app and more a logistics promise with a catalogue on top: the home screen, the search ranking, the store assortment, the rider allocation and the fee structure all exist to keep that promise on time and at a cost that does not bleed the company dry.

The business model is a thin-margin retail spread (Zepto buys and sells inventory, or operates through seller entities depending on regulation) plus a growing stack of customer fees - delivery fees below a cart threshold, a small-cart fee, a handling fee, surge or rain fees at peak, and a paid membership (Zepto Pass) that waives some of them - plus advertising revenue from brands bidding for shelf space inside search and category pages. Zepto has stretched beyond groceries into electronics, beauty, toys, pharmacy-adjacent items and hot food through Zepto Cafe, which runs kitchens inside or beside dark stores and turns the same 10-minute rail into a coffee and snacks business with much higher gross margin.

The risk is that the promise is measured almost entirely on speed while the failures that erode trust happen elsewhere: an item silently missing from the bag, a short-dated or damaged pack of milk, a "10 minutes" label that becomes 25 in the rain, a cart total that grows by three or four separate fees at checkout, and a refund flow that works but asks the customer to prove what went wrong with photos. Competition with Blinkit, Swiggy Instamart, Flipkart Minutes and Amazon Now is intense and largely funded by discounts, which keeps frequency high but loyalty shallow - many households keep two or three quick commerce apps installed and pick by price or ETA each time. The opportunity is to make order accuracy and freshness as visible and accountable as speed, and to make the fee stack feel like fair value rather than friction.

---

## 1) Positioning

**What it is:** Zepto is an Indian quick commerce app that delivers groceries, fresh produce, household essentials, personal care, electronics, gifts and cafe food in roughly 10 minutes from a network of dark stores across major and tier-2 cities, available on Android, iOS and web.

**Core promise:** Whatever you ran out of, at your door before you would have reached the shop.

**Design principle:** Remove every second between intent and delivery. Search opens instantly with recent and frequently bought items, the cart sits one tap away, the ETA is shown on every screen, payment defaults to the last UPI method, and the order tracking screen is a live countdown. Anything that adds a decision (substitutions, delivery slots, detailed product comparisons) is minimised or removed.

**PM thesis:** In a market where the neighbourhood kirana already offers proximity, credit and familiarity, the winner is the player that converts proximity into a reliable software promise. Dark store density is the moat, but it is a capital moat, not a network effect: any well-funded competitor can open stores in the same pin codes. The durable advantages are therefore operational (assortment tuned per store, picking speed, rider utilisation, wastage control) and behavioural (being the app a household opens first). The long-term question is whether Zepto can earn that first-open habit through reliability and fair pricing rather than discounts, because discounts are the one lever every competitor can match.

### Target users

| Segment | Primary JTBD | Activation trigger | Estimated share of orders | LTV tier |
|---|---|---|---|---|
| Young urban professionals (single or couple, 22-35) | Top up essentials without planning; late-night and weekend needs | First order that arrives in under 10 minutes when something ran out | ~35% | High - very high frequency, small to medium baskets |
| Nuclear families in metros | Daily milk, bread, fruit and vegetables; weekly top-up | First week where daily essentials came from Zepto instead of the kirana | ~30% | Very high - daily orders and large weekend baskets |
| Students and hostel or PG residents | Snacks, instant food, stationery, late-night cravings | First late-night order delivered | ~10% | Low to medium - frequent but small and price-sensitive |
| Impulse and occasion buyers | Gifts, party supplies, flowers, last-minute festival items | First occasion rescued (forgotten gift, guests arriving) | ~10% | Medium - high basket, low predictability |
| Cafe and snack customers (Zepto Cafe) | Coffee, snacks and quick meals in minutes | First cafe order bundled with groceries | ~10% | Medium to high - high margin, habitual |
| Emergency and household-repair needs | Batteries, chargers, cleaning supplies, basic medicines and first aid | First "saved the day" order | ~5% | Low - rare but trust-defining |

*Estimated shares based on public statements, media reporting, industry data and product positioning - not internal Zepto data.*

### When Zepto wins vs. loses

**Wins when:**
- The need is urgent and small - milk for morning tea, a charger before a trip, ice for guests already at the door.
- The customer lives in a dense metro neighbourhood within the dark store radius.
- The basket is made of high-velocity branded items that every store stocks (packaged food, dairy, personal care).
- The customer pays digitally and values not having to step out (late night, rain, work from home, young children).
- Zepto is running a price or cashback that beats the competing app on the same items.

**Loses when:**
- The shop is a monthly stock-up where price per kg matters more than speed - modern trade, DMart, BigBasket scheduled and Amazon win on price and assortment.
- The customer needs depth (twelve kinds of rice, a specific regional brand, a niche medicine) that a dark store of a few thousand SKUs cannot hold.
- Fresh produce quality matters and the customer can choose by hand at the sabzi vendor.
- The kirana gives credit, home delivery and personal trust that the app cannot replicate.
- Peak load (rain, festivals, cricket finals) stretches the ETA and the competitor's store nearby happens to have more riders.

---

## 2) Product model (objects + primitives)

### Core objects

| Object | Role | Key behaviour |
|---|---|---|
| **Dark store** | A small, closed-to-public fulfilment centre serving a radius of a few kilometres | Holds a curated assortment; picking racks laid out for speed; owns stock levels, batch and expiry data |
| **Serviceability zone** | The polygon a dark store can serve within the ETA promise | Determines whether an address is serviceable, which store fulfils it and the ETA shown |
| **SKU and store listing** | A product as stocked in a specific store | Price, MRP, discount, stock count, image, pack size; availability differs by store and time |
| **Cart** | The basket being built | Running total, free-delivery threshold progress, fees, coupon and membership eligibility |
| **Fee stack** | Charges on top of item value | Delivery fee (below threshold), small-cart fee, handling fee, surge or rain fee, late-night fee in some areas; partly waived by Zepto Pass |
| **Order** | A placed, paid basket | Packed by a picker, handed to a rider, tracked live; may be partially fulfilled |
| **Picker task** | Instructions for packing an order | Rack locations, quantities, scan-to-confirm; target pick and pack time in seconds |
| **Rider assignment** | A delivery partner for one or more orders | Assigned on packing; batching of nearby orders at peak; live location shared with the customer |
| **Zepto Pass** | Paid membership | Waives or reduces delivery fees above a threshold, member-only prices, extra discounts |
| **Issue and refund ticket** | Post-delivery problem report | Missing item, damaged, expired, wrong item, quality; refund to wallet or source, often requiring a photo |
| **Zepto Cafe item** | Freshly prepared food and beverages | Made in a kitchen co-located with the store; separate prep time added to the ETA |
| **Sponsored placement** | Brand ad inside search, category or banner | Pays for rank or visibility; must coexist with relevance and speed |

### Key event schemas (inferred from product behaviour)

```json
{
  "event": "app_opened",
  "properties": {
    "user_id": "u_7Kq2Lm",
    "session_id": "s_A81x",
    "address_id": "addr_44",
    "store_id": "ds_blr_hsr_03",
    "serviceable": true,
    "eta_shown_minutes": 9,
    "surge_active": false,
    "local_time": "07:42"
  }
}

{
  "event": "item_added_to_cart",
  "properties": {
    "user_id": "u_7Kq2Lm",
    "sku_id": "sku_milk_toned_500ml",
    "store_id": "ds_blr_hsr_03",
    "source": "search",
    "query": "milk",
    "rank_position": 2,
    "is_sponsored": false,
    "price_inr": 27.00,
    "stock_at_add": 46
  }
}

{
  "event": "order_placed",
  "properties": {
    "order_id": "o_ZP91822",
    "user_id": "u_7Kq2Lm",
    "store_id": "ds_blr_hsr_03",
    "item_count": 7,
    "item_value_inr": 412.00,
    "delivery_fee_inr": 0.00,
    "handling_fee_inr": 11.00,
    "small_cart_fee_inr": 0.00,
    "surge_fee_inr": 0.00,
    "is_pass_member": true,
    "payment_method": "upi",
    "eta_promised_minutes": 9
  }
}

{
  "event": "order_delivered",
  "properties": {
    "order_id": "o_ZP91822",
    "pick_pack_seconds": 104,
    "rider_wait_seconds": 35,
    "travel_seconds": 361,
    "total_minutes": 8.3,
    "items_ordered": 7,
    "items_delivered": 6,
    "partial_fulfilment": true,
    "customer_notified_of_shortage": false
  }
}

{
  "event": "issue_reported",
  "properties": {
    "order_id": "o_ZP91822",
    "issue_type": "item_expired_or_near_expiry",
    "sku_id": "sku_bread_wholewheat",
    "photo_uploaded": true,
    "minutes_after_delivery": 22,
    "resolution": "refund_to_wallet",
    "resolution_seconds": 48
  }
}
```

### Key primitives

- **Hyperlocal store binding:** Every session is bound to one dark store based on the delivery address. The catalogue, prices, stock and ETA the user sees are that store's, not a national catalogue. This makes the promise achievable but means two users a kilometre apart can see different assortments, and a product that "disappeared" may just be out of stock in one store.
- **ETA as a first-class UI element:** The minutes-to-delivery number appears at the top of almost every screen. It sets expectations, but it is also a constant public test - when it slips, the user notices immediately.
- **Curated assortment, not endless aisle:** A dark store holds a few thousand SKUs chosen for velocity. Assortment is the main lever for both basket size and wastage. Long-tail demand is pushed to the larger "super stores" or not served.
- **Fee stack instead of markup:** Rather than raising item prices, Zepto charges separate, small fees (handling, small cart, delivery, surge). Each is modest, but together they can add a meaningful share to a small basket, and they appear late in the flow.
- **Free-delivery threshold as basket engine:** A progress bar ("Add Rs X more for free delivery") pushes users to add items. It reliably lifts average order value and also nudges impulse purchases.
- **Membership as fee insurance:** Zepto Pass converts the fee stack into a subscription. Members order more often and are less likely to compare apps, which makes Pass a retention tool as much as a revenue line.
- **Photo-based self-serve refunds:** Missing, damaged or expired items are reported in-app, usually with a photo, and refunded within minutes to a wallet or original payment method. Fast for the honest customer, but the burden of proof sits with the customer and the failure is not prevented.
- **Sponsored shelf space:** Brands pay for placement in search and categories. Ads are a high-margin revenue line and also compete with organic relevance and with the user's urgency.
- **Cafe on the same rail:** Zepto Cafe adds prepared food with a separate prep step, sharing riders and stores. It raises margin per order and frequency, at the cost of a more complex ETA.

---

## 3) Core loops

### Loop A - Need -> Open app -> Order -> 10-minute delivery -> Habit (frequency loop)

```
Household runs out of something or feels a craving ->
Opens Zepto (default app) and sees a short ETA ->
Searches or reorders in under a minute; pays by UPI ->
Order arrives within the promised time ->
The next small need goes straight to the app instead of the shop
```

**Reinforcement:** Each on-time delivery makes the app the reflexive answer to "we are out of X". Frequency compounds because the cost of ordering (time, effort) falls below the cost of walking to a shop. High-frequency users order several times a week.

**Failure mode:** One badly timed failure - milk that arrives in 28 minutes when the child is waiting for breakfast, or that arrives without the milk - teaches the household that the app is not reliable for the moments that matter most. Because most users have a second quick commerce app installed, the cost of switching is a single tap.

**Loop metric:** Orders per monthly active user; share of orders delivered within the promised ETA; weekly retention by on-time delivery share in the first five orders; first-app-opened share (when trackable through surveys).

**Key events:** `app_opened`, `search_performed`, `order_placed`, `order_delivered`, `reorder_tapped`

---

### Loop B - Demand data -> Assortment -> Availability -> Conversion -> More data (store intelligence loop)

```
Orders, searches and "notify me" taps reveal demand per store ->
Assortment and replenishment are tuned per store and per hour ->
More searches find the item in stock ->
Higher conversion and bigger baskets ->
More data improves forecasting and lowers wastage
```

**Reinforcement:** Every store becomes more precisely matched to its neighbourhood over time. Search queries with no result are a direct signal of missing assortment.

**Failure mode:** Out-of-stock events that are not visible as demand. If a SKU is hidden when stock reaches zero, failed demand looks like no demand and the forecast learns to stock less. Fresh categories add the opposite risk: over-stocking produces wastage and the temptation to dispatch short-dated stock.

**Loop metric:** Search-to-cart rate; null-result search rate per store; in-stock rate for top 500 SKUs; fresh wastage as a share of fresh sales; share of orders partially fulfilled.

**Key events:** `search_performed`, `search_null_result`, `notify_me_tapped`, `stock_out`, `inventory_replenished`, `item_written_off`

---

### Loop C - Discount -> Trial -> Frequency -> Fee and ad monetisation (economics loop)

```
Discounts, cashback and free delivery attract and reactivate users ->
Users order frequently and build baskets above the free-delivery threshold ->
Store throughput rises; fixed costs per order fall ->
Fees, Pass subscriptions, private labels and brand ads add margin ->
Margin funds the next store opening and the next discount
```

**Reinforcement:** Dark store economics are a throughput game. A store that crosses a certain number of orders per day moves from loss-making to contribution positive, which funds expansion into the next neighbourhood.

**Failure mode:** Discount dependency. Users acquired on discounts compare apps every order and churn when the offer moves. Monetisation pressure then shifts to fees, which feel like hidden charges and push users to compare again. Meanwhile ads can push lower-relevance products into search during urgent missions.

**Loop metric:** Contribution margin per order; orders per store per day; share of orders with a discount; average fee per order as a share of item value; Pass penetration among active users; ad revenue per order.

**Key events:** `coupon_applied`, `fee_displayed`, `pass_purchased`, `sponsored_item_clicked`, `order_placed`

---

### Loop D - Problem with order -> Report -> Refund -> Trust or churn (trust repair loop)

```
Customer unpacks the bag and finds an issue (missing, damaged, expired, wrong) ->
Reports in-app, often with a photo ->
Refund or replacement is issued quickly ->
Customer decides whether to trust the next order ->
Issue signal should feed back into picking, stock and store quality
```

**Reinforcement:** Fast, no-argument refunds make many customers forgive single failures. A refund in under a minute is a better experience than most offline returns.

**Trust dimension:** This is where Zepto is structurally weakest. The refund repairs the money, not the moment - the guests still have no ice, the baby still has no milk. Partial fulfilment is often discovered at the door rather than before packing, and expiry and freshness are not visible at purchase. Customers learn to check every bag, which is the opposite of the effortless promise. Issue data is valuable for store operations, but it rarely reaches the customer as visible accountability (store quality scores, freshness guarantees).

**Loop metric:** Order defect rate (any issue reported per 100 orders); missing-item rate; near-expiry complaint rate; refund resolution time; 30-day order frequency after a defect vs. after a clean order.

**Key events:** `issue_reported`, `refund_issued`, `replacement_dispatched`, `order_defect_logged`

---

## 4) Activation funnel

| Stage | Observable signal | Drop-off risk | PM lever | Target metric |
|---|---|---|---|---|
| Install | App installed via ad, referral or word of mouth | Low | Referral credits; performance marketing in serviceable pin codes | >80% open within 24 hours |
| Address and serviceability | Location set; store found | **Critical** - unserviceable or long ETA ends the session | Expansion; "coming soon" waitlist; clear radius messaging | >90% of opens from serviceable addresses |
| Browse and search | Finds the item they came for | High - out of stock or not in assortment | Search synonyms and vernacular queries; substitutes; notify me | >70% of sessions add to cart |
| Cart and fees | Sees total with fees | High - fee stack surprises first-time users | First-order free delivery; fee explanation; threshold progress | >65% of carts reach checkout |
| Payment | Pays via UPI, card, wallet or cash on delivery | Low to medium - UPI failures at peak | UPI intent; saved methods; payment retry | >95% payment success |
| First delivery | Order arrives | **Critical** - late or incomplete first order | Prioritise first orders in picking and rider allocation | >95% on time; >98% complete |
| Second order | Orders again within 7 days | High - first order was a discount trial | Reorder prompts; second-order offer; Pass trial | >45% place a second order within 7 days |
| Habitual user | 4+ orders in 30 days | Medium | Daily essentials nudges (milk, bread); Pass | >30% of new users at day 30 |
| Member | Buys Zepto Pass | Medium | Fee savings calculator; trial periods | >20% of habitual users |

**Activation cliff:** The visible cliff is serviceability and assortment: the user wanted something and it was not available. The invisible cliff is the first delivery's completeness. A first order that arrives on time but with one item missing is counted as a delivered, on-time order in operations dashboards. The customer, however, learns that they have to check the bag and keep the kirana as a backup, and the second order never comes. Second-order rate split by first-order defect status is the metric that exposes it.

---

## 5) User journeys

### Happy path - Morning breakfast rescue

1. 7:40 am, a parent in Bengaluru realises there is no milk or bread.
2. Opens Zepto; ETA shows 9 minutes; recent items include their usual milk and bread.
3. Adds both plus eggs; cart passes the free-delivery threshold for Pass members; pays with saved UPI.
4. Picker packs in under two minutes; rider is assigned as the bag is sealed.
5. Live tracking shows the rider arriving; delivery at 8 minutes.
6. Breakfast happens on time; the parent does not think about the kirana.

**Value delivered:** A morning crisis solved without leaving home, faster than walking to the shop.

**Key events fired:** `app_opened`, `reorder_tapped`, `order_placed`, `pick_completed`, `rider_assigned`, `order_delivered`

---

### Happy path - Friday evening party top-up

1. Friends arrive earlier than expected; the host needs ice, soft drinks, chips and disposable cups.
2. Searches "party" and sees a curated collection; adds 12 items.
3. Order delivered in 11 minutes despite evening load; a Zepto Cafe coffee is added on the way.
4. Host orders again an hour later for more ice.

**Value delivered:** The party never stalls; the app becomes the default for occasions.

**Key events fired:** `collection_viewed`, `order_placed`, `cafe_item_added`, `order_delivered`, `repeat_order_same_day`

---

### Edge case 1 - Silent missing item

**Scenario:** A customer orders seven items including baby formula. The store's system showed one unit in stock, but the picker could not find it (misplaced on a different rack). The order is dispatched with six items to protect the ETA.

**Failure pattern:**
1. The app does not tell the customer before dispatch that an item is missing.
2. The customer discovers the gap at the door, after the rider has left.
3. The refund for the formula is issued in a minute after a photo of the bag.
4. The customer now needs formula urgently and the same store shows it as out of stock.
5. The customer opens a competing app and orders there.

**PM implication:** Speed is optimised at the expense of completeness, and the customer pays for the trade-off without being asked. A pre-dispatch shortage notice ("Formula is unavailable - add a substitute, cancel the item, or wait 3 more minutes") would let the customer decide. The metric that matters is not refund speed but share of shortages the customer knew about before the bag was sealed.

---

### Edge case 2 - Near-expiry dairy and bread

**Scenario:** A customer receives curd with two days left and bread with one day left, bought for the whole week.

**Failure pattern:**
1. The product page shows a generic image and price, not the batch or expiry of the unit that will be picked.
2. Pickers pick the first unit they reach; first-expiry-first-out is not always enforced under time pressure.
3. The customer reports the issue and gets a refund, but loses trust in fresh categories.
4. The household goes back to the local dairy for daily curd and bread.

**PM implication:** Fresh and dairy are the highest-frequency categories and the anchor of the daily habit. Freshness is invisible at purchase and only enforceable by complaint. Showing a guaranteed minimum shelf life per category, enforcing scan-based expiry checks at packing, and making store-level freshness scores visible would turn a hidden quality risk into a trust signal. Public reporting of regulatory hygiene actions at some quick commerce dark stores in 2025 makes this more urgent.

---

### Edge case 3 - Rain, surge fee and a 30-minute "10-minute" order

**Scenario:** Heavy rain in Mumbai at 8 pm. The app still shows 10 to 12 minutes; at checkout a rain fee is added. The order arrives in 34 minutes.

**Failure pattern:**
1. ETA prediction lags real rider supply and road conditions.
2. The customer pays a surge fee and still gets a late delivery.
3. There is no automatic compensation for missing the promise.
4. The customer feels charged more for a worse service.

**PM implication:** When a fee is attached to a degraded condition, the promise must adjust honestly before the order, not after. Options: show a realistic ETA range at peak, waive the rain fee automatically if the order misses its ETA by a margin, or offer a scheduled slot. The guardrail is ETA accuracy (absolute error between promised and actual time), not just average delivery time.

---

### Edge case 4 - Fee stack on a small basket

**Scenario:** A student orders a Rs 99 snack at 11 pm. The checkout shows a delivery fee, a small-cart fee, a handling fee and a late-night fee. The total is well above the item price.

**PM implication:** Each fee is defensible on unit economics, but stacked together and revealed at checkout they read as hidden charges, and social media regularly calls out quick commerce fee stacks. A single, consistent "service fee" shown in the cart from the first item, with a clear threshold and Pass savings, would preserve revenue while removing the feeling of being tricked. The trade-off is that a visible fee early may reduce small-basket conversion, which is partly the point - small baskets are the least profitable orders.

---

## 6) Competitive analysis

| Competitor | Core strength | Where they win | Zepto's counter | Win/loss verdict |
|---|---|---|---|---|
| **Blinkit (Eternal, formerly Zomato)** | Largest quick commerce network; strong in North India; Zomato customer base and ads business | Delhi NCR and North India; broad assortment; electronics and gifting | Speed-first operations; cafe; strong presence in Mumbai and Bengaluru | **Blinkit leads on scale; Zepto competes on operations and growth** |
| **Swiggy Instamart** | Swiggy food delivery base and cross-sell; Swiggy One membership | Users already in the Swiggy app; bundled membership | Standalone focus; faster expansion; cafe | **Close contest; Instamart wins existing Swiggy users** |
| **Flipkart Minutes** | Flipkart customer base, supply chain and brand relationships | Electronics, value pricing, Flipkart Plus users | Grocery depth and daily habit | **Flipkart is a fast-growing challenger in non-grocery** |
| **Amazon Now and Amazon Fresh** | Amazon Prime base, logistics, trust in returns | Prime members, planned grocery, long-tail assortment | 10-minute density in core cities | **Amazon wins planned shops; Zepto wins urgency** |
| **BigBasket (BB Now) and JioMart** | Tata and Reliance backing; fresh supply chains; retail stores | Fresh produce, monthly shops, price-sensitive households | Speed and app experience | **Incumbents win fresh and monthly; Zepto wins top-ups** |
| **Neighbourhood kirana** | Proximity, credit, personal trust, no fees | Daily essentials, loose items, credit-based households | Convenience, digital payment, late-night availability | **Kirana still wins credit and loyalty; Zepto wins time-poor urban users** |

### Competitive benchmarks - specific observable dimensions

| Dimension | Zepto | Blinkit | Swiggy Instamart |
|---|---|---|---|
| Delivery promise shown | ~10 minutes, live ETA on every screen | ~8-15 minutes | ~10-15 minutes |
| Membership | Zepto Pass (fee waivers, member prices) | No standalone membership at time of writing | Swiggy One (bundled with food delivery) |
| Fee transparency | Multiple small fees; shown at checkout | Multiple small fees | Multiple small fees |
| Prepared food | Zepto Cafe in-store kitchens | Bistro (separate app) | Swiggy food delivery cross-sell |
| Pre-dispatch shortage notice | Limited; often discovered at door | Limited | Limited |
| Freshness and expiry visibility | Not shown per unit | Not shown per unit | Not shown per unit |
| Refund flow | In-app, photo-based, fast | In-app, photo-based, fast | In-app, photo-based, fast |
| Ads in search | Yes, sponsored listings | Yes, large ads business | Yes |

**Zepto's structural advantage:** Zepto was built from day one as a quick commerce company, not as a feature of a food delivery app, so its stores, assortment and operations are tuned for the 10-minute promise, and Zepto Cafe gives it a margin lever peers are still building. The decisive question is whether that operational focus can extend from speed to order accuracy and freshness. On speed the top three players are close to parity; on trust in the contents of the bag, nobody has yet differentiated.

---

## 7) Trade-offs

| Trade-off | Current bias | Cost | Alternative |
|---|---|---|---|
| Speed vs. completeness | Dispatch on time even if an item is missing | Silent shortages; customers check every bag | Pre-dispatch shortage notice with customer choice |
| Curated assortment vs. choice | Small, high-velocity assortment | Long-tail needs pushed to competitors | Larger super stores; next-day delivery for long tail |
| Fees vs. item markup | Separate small fees | Feels like hidden charges; fee screenshots on social media | Single service fee shown from first item; Pass as the clear opt-out |
| Discounts vs. profitability | Heavy discounting to win share | Shallow loyalty; app-switching | Membership value, reliability and private labels |
| Ads revenue vs. search relevance | Sponsored listings in search | Urgent missions interrupted by ads | Cap sponsored slots on short, navigational queries |
| Optimistic ETA vs. honest ETA | Short ETA displayed by default | Broken promises at peak | Range-based ETAs at peak; auto-compensation |
| Category expansion vs. core reliability | Rapid expansion into cafe, electronics and more | Ops complexity; fresh quality attention diluted | Category-level quality gates before expansion |

---

## 8) Metrics framework

### North Star

**Perfect orders per week (on time, complete, and with no reported quality issue)**

Rationale: Orders per week measures demand, and average delivery time measures speed, but both count a late or incomplete order as a success. A perfect order captures the full promise - fast, everything that was ordered, in good condition. It grows with frequency, but it cannot be gamed by discounts or by dispatching incomplete bags to protect the ETA.

### Input metrics (leading indicators)

| Metric | Estimated baseline | Target | Why it matters |
|---|---|---|---|
| On-time delivery (within promised ETA) | ~85-90% | >93% | Core promise |
| ETA absolute error | ~3-5 minutes at peak | <2 minutes | Trust in the number shown |
| Order completeness (all items delivered) | ~95-97% | >99% | Silent shortages break the habit |
| Order defect rate (any issue reported) | ~2-4% of orders | <1.5% | Captures missing, damaged, expired, wrong |
| Search null-result rate | ~8-12% of searches | <6% | Assortment fit per store |
| Second order within 7 days for new users | ~40% | >50% | Activation quality |
| Zepto Pass penetration among monthly actives | ~15-25% | >30% | Retention and fee acceptance |

### Guardrail metrics

| Metric | Threshold | Why it is a guardrail |
|---|---|---|
| Contribution margin per order | Must not fall by more than Rs 2 from completeness or freshness changes | Unit economics are thin |
| Average delivery time | Must not rise more than 1 minute | Completeness checks must not erode speed |
| Fresh wastage as share of fresh sales | Must not rise more than 0.5 pp | Freshness guarantees can increase write-offs |
| Fee complaints per 1,000 orders | Must fall | Fee changes must improve perceived fairness |
| Rider and picker safety incidents | No increase | Speed pressure must not shift risk to workers |

---

## 9) Open questions

1. **Completeness vs. speed:** Would customers accept an extra minute or two to be told about a shortage and choose a substitute before dispatch, and how does that change on-time rates and second-order retention?

2. **Freshness visibility:** Should Zepto guarantee and display a minimum shelf life for dairy, bread and produce, and can scan-at-pack enforcement work within the pick-time target?

3. **Fee design:** Would a single, transparent service fee (with Pass as the clear opt-out) hold revenue while reducing fee complaints and app comparisons?

4. **Ads and urgency:** How many sponsored slots can a short, urgent query like "milk" carry before relevance and conversion suffer?

5. **Profitability path:** As discounts fall across the industry, does frequency hold through reliability and Pass, or does demand migrate to whichever player is still subsidising?

6. **Worker model:** How should rider incentives and 10-minute messaging evolve to keep the promise without pushing unsafe riding or picker burnout, especially under regulatory scrutiny of gig work?

---

*All metrics are directional estimates based on publicly observable product behaviour, public statements, media reporting, and industry benchmarks - not internal Zepto data.*
