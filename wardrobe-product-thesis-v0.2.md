# Product Thesis v0.2: for final review (2026-12-07)

**Working name:** ClothesAtlas. The final name is undecided and needs trademark and commercial availability checks (§7).
**Status:** for approval. No prototype, UI or code until the thesis is approved.

**How to read this:**
- **D** = decided (agreed in our discussion)
- **H** = working hypothesis (our current best answer; it may change)
- **V** = assumption that still needs validation with real users or experts
- **[F✓]** = fact checked this session (sources at the end)
- **[F~]** = reported by one source or by the company itself
- **[F]** = general knowledge, not checked this session

No market sizes, competitor timelines or willingness-to-pay figures are stated as facts.

---

## 1. The thesis in brief
| | |
|---|---|
| **Core question** | *What should I own?* |
| **Core problem** (V) | People who care about what they own have no reliable way to judge whether something deserves a place in their wardrobe. Stores, feeds and AI shopping tools judge items one at a time and are built around adding more. So wardrobes grow, overlap and lose coherence instead of getting better. |
| **Initial audience** (D) | Design-conscious menswear enthusiasts who already think in curated collections: people drawn to architecture, industrial design, cars, watches, technical clothing and contemporary fashion. Later, gender-neutral and global. |
| **Core promise** (H, wording) | *A wardrobe that gets better, not bigger.* |
| **What makes it unique** (D) | A finite collection in which every addition is a trade. Each trade is judged by its effect on the whole collection, and "no change" is a valid answer, often the best one. |
| **AI's role** (D) | A **personal design director**. It first understands the user's taste deeply (a mirror), then carefully suggests directions that extend it (a mentor). It never imposes a universal standard of taste and never follows trends. |
| **Emotional value** (D) | Ownership, pride, aesthetic coherence, confidence in considered decisions, and the calm of a collection that feels complete. |
| **Brand** (D) | Part of the Atlas family, built on the shared principle **"Better through limits."** FocusAtlas decides what deserves your attention; this product decides what deserves a place in your wardrobe. |

## 2. Decided (D)
1. **Philosophy:** "Better through limits." Finite, not minimalist; this is not a minimalism app.
2. **Unit of value:** improving the whole collection through a trade, not how attractive a single item is.
3. **Audience:** a global commercial product, launched first to design-conscious menswear enthusiasts.
4. **Capacity:** the user sets the total. The AI suggests a balance across categories but never enforces it.
5. **One-in-one-out** is mandatory once the user owns as many items as their capacity.
6. **Replaced items must physically leave.** The app tells planned departures apart from completed ones, and shows reality honestly, without punishing or shaming.
7. **Transition:** people who own more than their capacity refine gradually. Nobody is forced to get rid of things immediately, and removing something in the app never counts as physically getting rid of it.
8. **The AI is a mirror first, then a mentor.** It's a design director, not a stylist. It never applies a universal standard of taste or follows trends, and the user always makes the final call.
9. **AI product discovery is part of the product.** It suggests a few candidates, each tied to what it would replace and why. It considers the user's taste, what they own, their budget, location and practical needs. **It is never an endless shopping feed.**
10. **Completion is allowed.** "Your wardrobe is in a good place. No changes recommended." New recommendations come only from meaningful changes: lifestyle, preferences, practical needs, or an item's condition.
11. **Numbers only where they mean something.** No artificial scores, gamification, addictive mechanics or features designed to drive daily use.
12. **The visual collection is central.** It should feel like a curated collection of design objects, not an inventory database.
13. **No affiliate revenue at launch.**
14. **A commercial product within a family of premium Atlas products**, sharing its values.
15. **Concept demo:** establishes the vision, aligns our understanding and tests appeal with potential users. It needs no working AI, live data, payments or production infrastructure, but it must convincingly show the product's unique value. Sample data is clearly labeled.
16. **Discovery in the commercial MVP:** limited, web-based, with availability checks and legitimate data sources. Quality of recommendations over quantity of products.

## 3. Ownership, capacity and planned replacements (resolution for approval)
This section settles the remaining contradiction: how capacity, physical ownership and planned replacements fit together.

**Item states**

| State | Physically owned? | Counts toward capacity? | Where it appears |
|---|---|---|---|
| **Collection** | Yes | Yes | The collection view, the object of pride |
| **Unsorted** (only during the transition) | Yes | Yes | A quiet area outside the collection. It can be itemized or just an estimated number. |
| **Leaving** (removal planned) | Yes | No, but it's shown in the honest total | A visible "Leaving" tray |
| **Gone** (sold, donated, recycled, given away, returned, thrown away) | No | No | The collection's history |
| **Considering** (a possible purchase, not owned) | No | No | Attached to a proposed trade |

**Rules**
1. **New items always enter the Collection**, never Unsorted.
2. **The trade rule uses what the user physically owns.** If Collection plus Unsorted is at or above capacity, adding any item means choosing one to leave. It can come from the Collection or from Unsorted. During the transition, this makes one-in-one-out meaningful from day one, without forcing anyone to get rid of things.
3. **Once traded out, an item is marked Leaving.** It becomes **Gone** when the user confirms how it left. There's no deadline. The app shows the honest state, e.g. *"40 in collection · 2 leaving · 0 unsorted,"* and asks about Leaving items once, in the seasonal review.
4. **An item can't drop back into Unsorted.** A Leaving item can return to the Collection only through another trade. Returning a purchase is the exception: the trade is simply undone, because the old item never left.
5. **Unsorted can only shrink.** Items leave it either by being moved into the Collection, which is free while the Collection has room and a trade once it's full, or by being marked Leaving. The transition ends when Unsorted is empty.
6. **Considering changes nothing** until the user confirms the purchase. At that point the new item enters the Collection and the item it replaces becomes Leaving.
7. **A worn-out item that's thrown away or recycled frees its slot.** Replacing it like-for-like needs no trade.
8. **Gifts are treated like any other acquisition.**
9. **Capacity can be changed at any time.** It's a deliberate act, and the change is recorded in the collection's history. (H: test whether people use this to dodge trades.)
10. **What counts** (H, default; the user can adjust):
    - Counted: clothing, outerwear and footwear.
    - Not counted: underwear, socks, sleepwear and sport-specific gear.
    - Accessories: the user chooses.

**Why it holds together:**
- One-in-one-out always reflects physical ownership.
- The digital collection can't become a place to hide things.
- Planned and completed removals stay separate.
- Nothing is a punishment: states are shown as facts, with no deadlines, streaks or nagging.

**Watch for:** items sitting in Leaving indefinitely. The honest total and the seasonal question are the first response. A limit on how many items can be Leaving at once stays a fallback, used only if this behavior shows up.

## 4. Core experience
1. **Begin.** The user sets a capacity, gives a rough count of what they own, and photographs or links 5–10 favorite pieces. They get a **taste reading** in precise design language (the mirror).
2. **Build.** The collection grows as an act of curation. Links and receipts bring in official images and details; photos are cleaned up. Every piece gets a place, and optionally a note or story.
3. **Understand.** The user sees the collection as a whole: which roles are covered, what overlaps, how pieces work together, and what's missing for their real life.
4. **Decide.** The user brings a candidate, or asks the design director to find a few for a specific need. They get a trade proposal showing **what is gained and what is lost**, and the user decides.
5. **Settle.** *"Your wardrobe is in a good place. No changes recommended."*
6. **See it get better.** A **collection history** records every trade and why it was made. Seasonal snapshots show how the collection has become stronger without growing. This is how improvement is shown without scores.
7. **Revisit** only when something meaningful changes: the season, lifestyle, climate, preferences, or an item's condition.

**How improvement is shown (D for the principle, H for the details):**
- Numbers only for things that can be counted: items, overlapping groups, how many combinations an item is part of.
- Words for things that are judged: coherence, how well the collection covers real life, how well a piece fits the user's aesthetic.
- The user's own rating for satisfaction: love, fine or regret.
- No overall score.

**Images (H):** use the official product image when an item can be identified; otherwise, a cleaned-up photo. Never show an AI-generated image of something the user owns without labeling it.

## 5. The personal design director: rules for the AI
1. **Mirror before mentor.** Suggestions about new directions come only after the user has confirmed the taste reading (H: the exact trigger).
2. **Every judgment is grounded in the user:** their collection, taste, life and budget. "It's trending" and "everyone should own" are never valid reasons.
3. **Mentor suggestions are labeled** as directions to consider, explained by how they connect to the user's existing taste, and kept rare (H: how often, and whether the user can adjust it).
4. **The default verdict is "keep."** A trade is proposed only when the improvement is clear, with both sides stated: what's gained and what's lost.
5. **It states its uncertainty,** especially about fit, fabric and construction, which photos and product data don't show reliably.
6. **The user's decision is final.** Disagreements are recorded and improve the taste model.
7. **Commercial interests never influence recommendations.** There's no affiliate revenue at launch.
8. **The user can always ask for discovery,** even after a "no change" verdict. The AI stays honest about whether the candidates would actually improve the collection.

## 6. Non-goals (D)
- Daily outfit suggestions, outfit-of-the-day
- Wear logging
- Virtual try-on
- Social feeds, followers, likes
- Scores, streaks, badges, levels
- A shopping feed or browsable catalog
- In-app checkout or AI-completed purchasing
- A resale marketplace
- Affiliate revenue at launch
- Sustainability scoring
- Minimalism or decluttering challenges
- Trend content
- Integrating thousands of retailers
- Shared accounts or bundles across Atlas products (for now)
- Features for other audiences before the launch audience is validated

## 7. Atlas brand strategy
**Shared values, and how each shows up in this product**

| Value | How it shows up here |
|---|---|
| Intentionality | Every addition is a decision, a trade |
| Quality over quantity | Finite capacity; the collection improves without growing |
| Clarity | Reasons for every recommendation; numbers only where they mean something |
| Intelligent decision-making | Judging a trade's effect on the whole collection |
| Aesthetic refinement | The collection presented as design objects |
| User autonomy | The user sets the capacity, makes the final call, and can export their data |
| Trust | No affiliate at launch; honest item states; uncertainty stated |

**Studio identity (H).** All Atlas products should share a design language (typography, spacing, restraint, tone of voice) and a common set of principles. Each keeps its own personality through color, materials and voice. A written Atlas standard can come later; it isn't needed for this thesis.

**Brand structure (decision pending).** There are three options:
- **Compound names** (FocusAtlas, ClothesAtlas): consistent, but each name relies on "Atlas," which is a common word.
- **A branded house** ("Atlas Focus," "Atlas Wardrobe"): the strongest family identity, but the hardest to protect legally if "Atlas" alone can't be registered.
- **Endorsed names** (a distinctive product name, "by Atlas"): each name is protectable, and Atlas becomes the studio's signature.

**[R]** Decide the structure with a trademark professional before investing further in the brand.

**Name risks:**
- **"Atlas" is already heavily used in software and AI.** OpenAI launched **ChatGPT Atlas**, an AI browser, on October 21, 2025 **[F✓]**. MongoDB Atlas and Atlassian are established software brands **[F]**. This could limit how well the family name can be protected and may cause confusion.
- **"Clothes" is literal and casual** compared with the vocabulary of the target audience ("wardrobe," "garments," "collection"). It names the object rather than the decision. A good name should be premium, short, easy to say worldwide, available in the software and fashion-related trademark classes, and fit the family.

**Long-term brand value (H).** Each product must be excellent on its own, because one weak product damages the whole family. Trust is the shared asset, so revenue must never quietly drift toward purchase incentives. A shared Atlas membership could later solve the low-usage problem across products, but only once there are at least two strong products.

## 8. Commercial strategy
**The viability bet (H).** A premium advisor that's used rarely but trusted highly can be a sustainable business if three things hold:
1. Its audience pays every year for judgment.
2. AI costs per member stay low because usage is driven by events, not daily habit.
3. New customers come mainly through trust and word of mouth, not paid ads.

**Revenue (H)**
- **Free:** building and viewing the collection, capacity and item states, and the first taste reading. This part is the source of pride and the way people discover the product, and it costs little to run.
- **Annual membership:** trade evaluations, AI product discovery, seasonal reviews, and the design director's suggested directions.
- **One-off paid analyses:** a full collection review, or a review at a life change, for non-members.
- **No affiliate revenue at launch (D).**
- **Price:** premium. The only reference found is Cladwell at about $59.99 a year in the US **[F✓, App Store snapshot]**. The actual price is untested.

**Costs (H, no figures yet)**
- **AI image recognition and reasoning** for each analysis. Discovery (searching, then checking product pages) is likely the most expensive request.
- **Background removal**, which can run on the device on iOS using Apple's built-in tools **[F]**, keeping server costs down.
- **Product data and images**, cost unknown. This is **the biggest commercial uncertainty**, because launching without affiliate programs closes the usual licensed route to product data (see Legal and IP risks below).
- **Design and engineering craft.** The quality of the experience *is* the product, so polish isn't optional.
- **An advantage in the philosophy:** a member who runs a few reviews and trades a year is cheap to serve compared with a daily-use AI app.
- **[R]** Measure the real cost of each analysis during the hand-run test, and set a target cost per member before the MVP.

**Finding customers (H)**
1. **Trust stories** ("the app that told me not to buy") through word of mouth and press.
2. **Content and essays** on finite wardrobes and what deserves a place, written for menswear and design communities.
3. **A shareable image of the collection** that users export themselves, not a social feed. This audience already likes to show its collections.
4. **Design recognition:** App Store editorial picks and design press.
5. **Cross-promotion with FocusAtlas,** if the two audiences overlap (V).

Paid advertising is probably a poor fit for a premium product people use rarely.

**Defensibility (H)**
- **Counter-positioning:** products whose revenue rises with purchases would find it hard to copy an advisor that often says "don't buy." This doesn't protect against subscription competitors such as Cladwell.
- Trust in the brand, and the quality of the design.
- The user's own collection history and taste model. Data export is allowed, because trust matters more than lock-in.

**Legal and IP risks**
1. **Trademark:** "Atlas" is crowded (§7). Get the name cleared in the launch markets before investing in it.
2. **Patents:** Vêtir reports a granted patent covering its digital closet, conversational AI styling and wardrobe management **[F~, one trade report]**. At least one other US patent on virtual closets and try-on exists, US 12,462,504 **[F~, listed in the USPTO Official Gazette; contents not reviewed]**. **[R]** Have a professional check, before commercial launch, that the product doesn't infringe existing patents.
3. **Product images and data:** copyright and website terms of use. Without affiliate programs, data access needs a legal review. Options: link out with minimal details; licensed data services; brand data partnerships that never affect rankings.
4. **Product claims:** the AI must not present unverified details (materials, availability) as fact. Availability is always shown with the time it was checked.
5. **Privacy:** wardrobe photos can include people and homes, and taste profiles are personal data. A global launch means meeting strict privacy laws (GDPR and similar), including data export and deletion.
6. **Demo materials:** using real brands' products and images publicly needs permission (§9).

## 9. Concept demo, hand-run test and commercial MVP
| | **Phase 0: Concept demo** | **Phase 1: Hand-run test** (research, not a product) | **Phase 2: Commercial MVP** |
|---|---|---|---|
| **Purpose** | Establish the vision, align our understanding, test appeal | Test the personal "aha" and the AI's credibility | Deliver real value; test whether people keep using it and pay |
| **Data** | One sample enthusiast, about 25–30 pieces. Scripted outputs, **labeled as demo** | Real wardrobes from 20–30 people in the launch audience | The user's own |
| **Collection** | Full visual design | n/a (results delivered by hand) | Full visual design |
| **Ownership model** | Shown: Collection, Leaving tray, Unsorted during a transition, history | Tested as rules | Working |
| **Taste reading and a suggested direction** | Scripted, showing the mirror and the mentor | AI-assisted, checked by hand | Live, editable |
| **Trade evaluation** | One trade with gains and losses, plus a "no change" verdict | Real cases, including deliberately balanced wardrobes | Live |
| **AI product discovery** | About 3 sample candidates for one specific need, each tied to the item it replaces. **Labeled demo data** | 20 real requests worked by hand, with size and region checks | Limited web discovery for specific needs, availability checked and time-stamped, legitimate sources |
| **Collection history** | A before/after across one season | n/a | Live |
| **Accounts, payments, live data** | No | No (price conversations only) | Yes, including a pricing test |
| **What it can prove** | Appeal and understanding; whether the difference is felt | Taste accuracy, trust in trade reasoning, whether discovery works, cost per analysis | Retention, willingness to pay, honest-state behavior |

**Demo material (H):** photograph real garments, for example the founder's own, for the sample collection. If the demo is shown outside private sessions, the discovery candidates should be fictional but realistic products. Use real retail products and images only with permission.

## 10. Working hypotheses (H)
1. The ownership model in §3, including that Leaving items don't count toward capacity.
2. Default counted categories (§3.10).
3. Capacity changes are deliberate and recorded, rather than limited to set times.
4. The trigger and frequency for the design director's suggested directions.
5. Revenue: a free collection, with judgment paid for through an annual membership and one-off analyses.
6. Usage driven by events keeps AI costs per member low.
7. Customers come mainly from trust, content, shared collection images and design recognition.
8. The brand structure (pending trademark clearance).
9. Collection history and seasonal snapshots are enough to make improvement visible.
10. Counter-positioning protects against competitors whose revenue depends on purchases.
11. Allowing data export builds more trust than it costs in lock-in.

## 11. Assumptions that need validation (V)
Set the pass threshold for each test *before* running it.

| # | Assumption | How to test it |
|---|---|---|
| V1 | The launch audience actually asks "What should I own?", and more than once | Interviews about their last 5 purchases and the last 5 items they let go |
| V2 | A self-set capacity feels meaningful, and people actually reach it | Hand-run test |
| V3 | A taste reading from 5–10 pieces feels accurate ("that's me") | Hand-run test |
| V4 | Mentor suggestions are welcome, not resented | Hand-run test |
| V5 | Trade reasoning persuades, and "no change" is trusted | Hand-run test, including balanced wardrobes |
| V6 | The AI can find 2–3 truly suitable products, available in the user's size and region | 20 requests worked by hand |
| V7 | Building the collection feels enjoyable, not like admin | Demo reactions, then MVP behavior |
| V8 | People come back to look at their collection unprompted | MVP |
| V9 | Annual membership or paid analyses are acceptable at a premium price | Price conversations in Phase 1, pricing test in the MVP |
| V10 | The difference is felt, not just claimed | Show users the demo and competitors' screens with branding removed |
| V11 | Legitimate product data and images are available without affiliate programs | Legal review and review of data sources |
| V12 | The name and family brand can be registered and used | Trademark clearance |
| V13 | Items marked Leaving actually leave | MVP behavior |
| V14 | The Atlas audiences overlap enough to cross-promote | After launch |

## 12. Contradictions resolved
| Contradiction | Resolution |
|---|---|
| Physical ownership vs. capacity vs. planned replacements | §3: the trade rule counts physical ownership; separate Leaving and Gone states; no slipping back into Unsorted; nothing changes until a purchase is confirmed |
| Mentor vs. "no universal taste" | Mirror first; suggestions grounded in the user's own taste, labeled, rare, never based on trends |
| AI product discovery vs. a wardrobe being complete | Discovery only for a specific need, at most about 3 candidates, no feed, default "no change," but the user can always ask |
| No affiliate vs. access to product data and images | Treated as the key commercial risk; licensed or link-out sources; legal review (V11) |
| Premium brand vs. a free tier | The free part is the user's own collection, which is cheap to run and the source of pride. The paid part is judgment. Needs validation (V9) |
| Commercial ambition vs. no engagement mechanics | Revenue comes from judgment at meaningful moments; growth comes from trust and word of mouth |
| Global product vs. a single launch audience | The core model is neutral; the vocabulary, templates and data sources are specific to the launch audience |
| A demo without real AI vs. proving unique value | The demo shows the mechanism convincingly with scripted outputs; personal accuracy is tested in Phase 1 |
| A family brand vs. a crowded "Atlas" | Trademark clearance first; the brand structure follows from it |
| Honesty vs. no punishment | States shown as facts; no deadlines, streaks or nagging; one seasonal question |

## 13. For approval
No open questions remain that would change the product's direction. Approving v0.2 means agreeing to:
1. The **decisions** in §2 and the **non-goals** in §6.
2. The **ownership model** in §3.
3. The **design director rules** in §5.
4. The **phase plan** in §9: Concept demo, then the hand-run test, then the commercial MVP.

The working hypotheses (§10) and validation items (§11) stay open by design. They're tested, not decided.

---

## Sources
- ChatGPT Atlas: [OpenAI announcement](https://openai.com/blog/introducing-chatgpt-atlas) · [TechCrunch, Oct 21, 2025](https://www.techcrunch.com/2025/10/21/openai-launches-an-ai-powered-browser-chatgpt-atlas)
- Vêtir patent: [Just Style](https://www.just-style.com/news/vetir-ai-closet-styling/)
- US 12,462,504: [USPTO Official Gazette](https://patentsgazette.uspto.gov/week44/OG/html/1540-1/US12462504-20251104.html)
- Cladwell pricing: [App Store](https://apps.apple.com/us/app/cladwell/id1140550878)
- Competitor facts: see `wardrobe-concept-review-v2.md`
