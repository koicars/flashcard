# Wardrobe App: Product Thesis Draft v0.1 (2026-12-07)

*For review, including by ChatGPT. This is the discovery phase: no prototype, UI or code until the thesis is agreed.*

**Tags:**
- **[F]** fact
- **[A]** assumption
- **[H]** hypothesis
- **[R]** recommendation

Competitor facts and their sources are in v2 (`wardrobe-concept-review-v2.md`). This document makes no claims about market size, competitor timelines or willingness to pay.

---

## 0. Corrections to v2
Three statements in v2 were speculation, phrased too confidently:
- *"About 80% of the described features already exist"*: an impression from comparing features, not a measurement.
- *"Within one or two years, general assistants will…"*: a guess about other companies' roadmaps.
- *"A competitor could ship a capsule mode in weeks"*: a guess about engineering effort.

What stands as fact is narrower. The competitors named in v2 publicly describe AI styling and shopping features that use the user's closet. In a limited search, I found no product that enforces a wardrobe capacity limit.

## 1. Evaluation of the revised decisions
1. **Philosophy: "Better through limits."** I agree, as an internal principle. My challenge: users don't want limits; they want a better wardrobe. The limit should be *felt* as what makes choices meaningful, not stated as the promise. Because the user sets the capacity, the philosophy is about **finite, not small**: a capacity of 80 is as valid as 30. That's what keeps it from reading as minimalism.
2. **Target: design-conscious menswear enthusiasts.** I agree; this is the strongest starting audience so far. **[F, not searched this session]** Watch media and forums already debate the ideal "three-watch collection," where each watch has a defined role. That's the same finite-collection thinking you want. Three challenges:
   - This group enjoys acquiring, so the limit has to feel like a sharper game, not a brake.
   - They have expert taste, so the risk of the AI's taste not being taken seriously is highest here.
   - Their brands, vintage pieces and resale habits (they often sell what leaves) have to be within discovery's reach.
3. **Capacity: set by the user, category balance suggested by AI, a transition period, and no confusing digital removal with physical removal.** I agree. The transition needs explicit states for items. Otherwise it either breaks the limit or breaks honesty (C2).
4. **Discovery: included, a few candidates, each trade explained. The demo uses labeled sample data; the MVP uses limited web discovery with availability checks.** I agree with this resolution. Three challenges remain:
   - "Available" must mean available **in the user's size, shipping to their country, at the time it's checked**.
   - Discovery should run only once a need is established. Otherwise it turns into a feed.
   - Data sources and image rights need checking before launch.
5. **Win condition: meaningful indicators, and the user decides.** I agree. The list is mixed, though: some indicators can be counted, some are judgments, and one is the user's own feeling. Each kind should be handled differently (C4).
6. **Completion: "No changes recommended."** I strongly agree. This may be the most distinctive behavior in the product. It has two consequences:
   - It must be a common answer that users trust. **[H]** AI models tend to suggest *something* when asked, so the product has to be designed and tested against that.
   - The business model must pay for judgment, not activity (C6).
7. **Onboarding: building a collection, with presentation essential.** I agree. My challenge is beautiful versus truthful. User photos are inconsistent, and making them look like a curated collection is a real design and technical problem. AI-"enhanced" images could misrepresent what the user actually owns (C5).
8. **Differentiation: "What should I own?"** See §4.
9. **Business model.** See §5.

## 2. Remaining contradictions and how to resolve them
| # | Contradiction | Recommended resolution |
|---|---|---|
| C1 | "Better through limits" vs. a capacity the user sets (it could be set so high it never matters) | **Finite, not small.** The AI suggests a capacity based on lifestyle and climate, and the user decides. The limit matters from the first trade onward; a high capacity just delays that moment. |
| C2 | The transition period vs. the limit vs. honesty about what is physically owned | Three explicit states. **Collection:** registered, counted, up to capacity; this is the curated object. **The Rest:** owned but not yet curated. Registering it is optional, and it can only shrink, never grow. **Leaving / Gone:** marked by the user when an item is actually sold, given away or thrown out. New items can only enter the Collection. An item traded out of the Collection is marked *leaving*, not moved to The Rest; otherwise trades would never reduce what the user really owns. No deadlines, no shaming: the app just shows the honest state. |
| C3 | AI-found products vs. "no endless optimization loop" | **Discovery is never a feed.** It runs only after a need is established, either by the AI's analysis or the user's request. It returns at most about 3 candidates, each tied to the item it would replace. The default result of any analysis is "no change." |
| C4 | Numbers are allowed vs. no false precision | Use **numbers only for what can be counted:** items, groups of redundant items, how many combinations an item is part of. Use **words for what is judged:** aesthetic coherence, how well real life is covered. Use **the user's own ratings for satisfaction:** love / fine / regret. No overall "wardrobe score." |
| C5 | Beautiful presentation vs. truthful representation | Use the official product image when the item can be identified (from a link, a receipt or an image search). Otherwise, use a cleaned-up user photo. Never show an AI-generated image of an owned item without labeling it. |
| C6 | Subscription vs. "your wardrobe is in a good place" | Charge for judgment and for an ongoing advisor, not for activity. Match pricing to the seasonal rhythm of use (§5). |
| C7 | Menswear launch audience vs. a gender-neutral, global product | The core model (collection, capacity, trades, roles) stays neutral. The taste vocabulary, role templates and discovery sources are specific to the launch audience in the MVP, and broadened later. |
| C8 | The AI's judgment vs. "the final judgment is the user's" | The AI judges against **the user's own taste and needs**, not a universal standard of good taste. It explains, and the user decides. When the user disagrees, the app records it and updates the taste model. |
| C9 | A concept demo with sample data vs. the personal "aha" | A demo built on a sample person can test whether people *want* this. It can't create the personal "that's exactly me" moment. That needs a separate test with real wardrobes (§7). |

## 3. Product thesis (draft v0.1)
**Core problem.** **[H]** People who care about what they own have no good way to judge whether something deserves a place in their wardrobe. Stores, social feeds and AI shopping tools judge items one at a time, and they're built around adding more. So wardrobes pile up duplicates and lose coherence instead of improving as a whole.

**Initial target audience.** Design-conscious menswear enthusiasts who already think in curated collections: people drawn to architecture, industrial design, cars, watches, technical clothing and contemporary fashion. Later, the product becomes gender-neutral and global.

**Core promise.** *A wardrobe that gets better, not bigger.* The internal principle is "Better through limits."

**Unique product mechanism.** A finite collection where every addition is a trade.
1. The user sets a total capacity, and the AI suggests a balance across categories and roles.
2. Once the collection is at capacity, adding an item means choosing which item it replaces.
3. The AI judges **the effect on the whole collection**: what the new item adds, minus what the outgoing item took with it. It judges against the user's own taste, life and budget.
4. "No changes recommended" is a full answer in its own right, not a fallback.
5. When there's a real need, the AI finds a few products that are available now, and explains what each would replace and why.

**Emotional value.** Pride of ownership, a wardrobe that looks coherent, confidence in considered decisions, and the calm of a collection that feels complete.

**Essential product rules.**
1. The user sets the capacity. It is finite, not necessarily small.
2. At capacity, every addition is a trade.
3. What the app shows matches what the user physically owns: Collection, The Rest (which can only shrink), and Leaving / Gone.
4. Every recommendation is a trade with reasons, never a bare "buy this."
5. The default answer is "keep what you have."
6. The AI looks for products only when there's an established need, and suggests only a few. There's no browsing feed.
7. Numbers are used only for things that can be counted. No overall scores, streaks or badges.
8. The user's judgment is final, and the AI learns from disagreement.
9. Revenue never depends on purchases. Any affiliate data or revenue is disclosed and kept out of how recommendations are ranked.
10. No shaming, and nothing designed to drive daily use.

**Core user experience.**
1. **Begin:** photograph or link 5–10 favorite pieces, and get a taste reading in precise design language.
2. **Build:** add pieces over time as an act of curation. Links and receipts bring in official images and details; photos are cleaned up.
3. **Understand:** see the collection as a whole: which roles are covered, which items overlap, how pieces work together, and what's missing for the user's real life.
4. **Decide:** check a candidate the user found, or ask the AI to find candidates for a specific need. The AI proposes a trade with its reasons, and the user decides.
5. **Settle:** "Your wardrobe is in a good place."
6. **Revisit** only when something meaningful changes: the season, lifestyle, climate, preferences, or an item wearing out.

## 4. Can the philosophy create a distinct experience, or is it only a marketing message?
**[H]** It's only a marketing message if the main screens are a closet grid, an outfits tab and a shop tab with a capacity badge added. That would be Whering or Alta with different copy.

It becomes a distinct experience only if the mechanism changes every core flow:
- **Adding an item** is a trade, not an upload.
- **A recommendation** is a swap with reasons, not a product card.
- **The AI's most common answer** is "no change." **[H]** Products whose revenue grows with purchases would struggle to copy a product that often advises against buying. (Strategy writers call this "counter-positioning.") It doesn't protect against subscription competitors such as Cladwell.
- **The collection view** is designed to be looked at, like a watch box or a design object, not scrolled through like an inventory.

**Test:** show target users the core flows of this product and of two competitors, with the branding removed. If they can't tell which one asks "What should I own?", the difference isn't in the product yet.

**A second risk.** **[H]** People ask "What should I own?" rarely. They ask "What should I wear?" and "What should I buy?" much more often. For the launch audience it may be a familiar question; for a broad audience it may have to be taught. Validate this before assuming the product scales.

## 5. Business model options
| Model | Fit | Risk |
|---|---|---|
| Monthly subscription | Simple | Doesn't match occasional, seasonal use; people cancel once the wardrobe feels complete |
| **Annual membership** | Matches the seasonal rhythm; feels like a collectors' club | Renewal depends on the year having felt valuable |
| One-time purchase | Matches "a wardrobe can be complete" | The AI and product searches cost money every time they run, which a single payment doesn't cover |
| **Paid analyses** (a full collection review, or a review after a move or job change) | Users pay when the value is real; no incentive to shop | Irregular revenue |

**[R]** A hypothesis to test:
- **Free:** building and viewing the collection. It's the source of pride and the way people find the product.
- **Paid:** the AI's judgment, through an annual membership that includes seasonal reviews and trade evaluations, plus one-off paid analyses for non-members.
- **No affiliate revenue at launch.** Revisit later only with disclosure, and with rankings that never see commission data.

There is no data on willingness to pay yet.

## 6. Concept demo vs. commercial MVP
| | Concept demo | Commercial MVP |
|---|---|---|
| Purpose | Show the experience; test whether people want it and understand it | Deliver the real value to real users; test whether they keep using it and pay |
| Wardrobe | One sample person (about 25 items) | The user's own, starting with favorites |
| Taste reading | Shown for the sample person | Generated from the user's pieces, and editable |
| Collection view | Full visual design | Full visual design |
| Capacity and item states | Shown, including the transition (Collection / The Rest / Leaving) | Working |
| Trade evaluation | One scripted example, plus the "no change" state | Live |
| Product discovery | About 3 sample candidates for one need, **clearly labeled as demo data** | Limited web-based discovery for specific needs. Size and region availability checked when recommended, with the date shown. Legitimate sources only |
| Accounts, payments, live data | No | Yes, including a pricing test |
| Can it show the personal "aha"? | No, only whether people want it | Yes |

**Demo note:** if the demo uses real brands' products and images, keep it private or get permission. Fictional but realistic products avoid rights issues if it's shown publicly.

## 7. Assumptions that need validation
| # | Assumption | How to test it |
|---|---|---|
| 1 | The launch audience asks "What should I own?" for real, and more than once | Interview 15–20 enthusiasts about their last 5 purchases and the last 5 items they let go |
| 2 | They see a self-set capacity as meaningful, not annoying | **Hand-run test:** do participants set a capacity they actually hit? |
| 3 | A taste reading from 5–10 pieces feels accurate | **Hand-run test:** AI-assisted readings from real photos; measure how often people say "that's me" |
| 4 | Users find the trade reasoning convincing, and trust "no change" instead of reading it as lazy | **Hand-run test** that includes some deliberately well-balanced wardrobes |
| 5 | The AI can find 2–3 truly suitable products, available in the user's size and region | Run 20 real upgrade requests by hand and count successes |
| 6 | Building the collection feels enjoyable, not like admin | Demo and MVP: how many users reach 10 items without being prompted |
| 7 | Users come back to look at the collection without being prompted | MVP: interviews and usage data |
| 8 | An annual membership or paid analyses are acceptable | Price tests with participants from the hand-run test |
| 9 | Users feel the difference, not just read about it | The unbranded flow comparison (§4) |
| 10 | Legitimate product data exists for the launch audience's brands, on acceptable terms | Review possible data sources before the MVP |
| 11 | The model works beyond menswear | After the launch audience; not now |

Set the pass threshold before running each test, so the results can't be read generously afterwards. The hand-run test (people send photos of their pieces and get back AI-assisted results prepared by hand) sits between the demo and the MVP. It's research, not a prototype.

## 8. Questions that change the direction
1. **Items that leave:** when an item is traded out of the Collection, must it be marked as physically leaving, or can it be moved to The Rest? I recommend "leaving." The alternative makes the limit mostly symbolic.
2. **The AI's role in taste:** should it only serve the user's existing taste (a mirror), or may it also suggest where their taste could go (a mentor)? This changes the AI's voice, the taste model and what discovery returns.
3. **Who the concept demo is for:** target users, investors and partners, or internal alignment? The answer decides whether the demo can be scripted or needs real AI working on real photos.
