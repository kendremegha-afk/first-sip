# FIRST SIP — Taste What's Next
### A proposed direct-to-consumer experience for the Sparkling Ice portfolio

*Independent exploratory concept created for interview discussion. Not an official Talking Rain or Sparkling Ice website. Product concepts, pricing, financial assumptions and analytics are illustrative.*

This is a single, self-contained HTML file. It needs no backend or API keys, has no external dependencies, and works fully offline. All state is saved in the browser's localStorage.

---

## What's in v2

| Area | Change |
|---|---|
| Brand connection | Framed throughout as a DTC experience for the existing Sparkling Ice portfolio. Existing flavors carry a "Sparkling Ice" brand line and their real formats (17 fl oz bottle; +Caffeine 16 fl oz can, 70mg caffeine). Hypothetical concepts are labeled "First Sip concept · not a real product". |
| Product imagery | Core flavors are drawn as bottles; +Caffeine flavors and concepts as cans. There's an **official image slot**: drop in images you're allowed to use and run `embed_images.py` (see below). |
| DTC Strategy (new BI tab, opens first) | A 30-second one-pager: why DTC, why not compete with retail, the 3 pillars, 5 guardrails, and the role of each channel (retail, marketplaces, owned DTC). |
| Profitability | 6-metric executive strip above the existing detailed model. New **pack-size economics** section (6 / 12 / 24) with per-pack cost inputs, weight-based shipping and a free-shipping threshold. |
| Innovation | 7 measures per concept, with pass/fail against the Scale gate. 4 illustrative decision gates, plus a prominent caveat that DTC buyers ≠ the retail population. |
| Consumer Intelligence | **From Consumer Interaction to Business Action**: a 7-step journey built only from this session's live interactions, kept visually separate from the synthetic baseline. |
| Presenting | ⛶ Present (full screen). The Guided Demo is 2:50, with timings per step, ← → keyboard navigation, and a one-click **Restart demo** that clears session data. |
| Pricing consistency | Free-shipping threshold is now $35 and the 24-pack is $35.99, so the 24-pack actually ships free. |

---

## 1. Adding official product images (optional, offline-safe)

I couldn't download official imagery from this build environment. The file includes an empty `OFFICIAL_IMAGES` slot instead; any product without an image keeps its illustration.

1. Create an `images/` folder next to the HTML file.
2. Name each image after its product id, e.g. `black-raspberry.png`, `orange-mango.webp`, `caf-triple-citrus.jpg`. Transparent PNGs of a single bottle or can look best. Keep each under about 300 KB.
   Product ids: `lemon-lime, pink-grapefruit, cherry-limeade, black-raspberry, kiwi-strawberry, pomegranate-blueberry, orange-mango, coconut-pineapple, peach-nectarine, classic-lemonade, black-cherry, grape-raspberry, caf-triple-citrus, caf-blue-raspberry, caf-strawberry-citrus`
3. Run: `python3 embed_images.py first-sip.html images/`
4. The images are now base64-embedded in the same single file, so it still works offline.

Only use imagery you have the rights to use. Hypothetical concepts should stay as illustrations, so no image of them can be mistaken for a real product.

## 2. Recommendation logic (unchanged)

Each in-stock flavor is scored, and the table is visible to shoppers under "How we matched you":
- **Profiles:** +3 per matching flavor profile.
- **Occasion:** caffeine +2 for morning or afternoon; −4 in the evening; crisp +2 with meals; functional +3 for workouts.
- **Priority:** zero sugar +1 for existing flavors; caffeine +4; functional +4; discovery gives concepts +3.
- **Adventurousness:** classics +2 for loyalists; concepts +1 for occasional explorers and +3 for the always-adventurous.

The top 4 are shown, at most 2 per category (1 if the shopper chose "variety" or "always trying something new"). Purchase frequency sets the suggested pack: Occasionally → 6, Weekly → 12, Several/Daily → 24.

## 3. Profitability model: assumptions (all illustrative)

**Monthly model (unchanged):**
- Net revenue = gross − discounts − refunds + shipping revenue, each counted once.
- COGS is taken on gross units shipped.
- Fees = % of amount collected + $0.30 per order.
- CAC is charged to new-customer orders only.
- Break-even orders = fixed opex ÷ (contribution per order − new share × CAC).
- Presets: Conservative, Base and Upside.

**Executive strip:** net revenue, gross margin, contribution per order before CAC, contribution margin after CAC, operating profit/loss and break-even order volume. All update live.

**Pack-size economics (per order):**

| Default input | 6-pack | 12-pack | 24-pack |
|---|---|---|---|
| Price | $9.99 | $18.99 | $35.99 |
| Product COGS | $2.70 | $5.40 | $10.80 |
| Packaging | $1.10 | $1.60 | $2.50 |
| Pick & pack | $2.40 | $2.70 | $3.20 |
| Carrier shipping (weight-based) | $9.20 | $12.90 | $17.60 |

- Free shipping applies at a $35 threshold. Below it, an $8.95 fee is charged. Payment fees are 2.9% + $0.30.
- Results at the defaults: 6-pack +$2.69 (14.2%), 12-pack +$4.23 (15.1%), 24-pack +$0.55 (1.5%, because shipping is free).
- The model also shows each pack's contribution "if the customer pays shipping" vs "if shipping is free", plus carrier cost per unit.
- Insights flag any pack that loses money under free shipping.

**Limitations:** single-month steady state; flat zone-averaged carrier rates; linear CAC; no tax, seasonality, inventory carrying cost or retail halo/cannibalization; a geometric repeat model.

## 4. Innovation decision gates (illustrative)

**Measures per concept:** consumer interest (top-2 intent), trial conversion, satisfaction (average rating), 60-day repeat, contribution margin, sample size and operational feasibility.

| Decision | Rule |
|---|---|
| **Scale** | Sample ≥ 800, interest ≥ 50%, trial ≥ 4%, satisfaction ≥ 4.0, repeat ≥ 25%, contribution ≥ 18%, and feasibility High or Medium |
| **Continue testing** | Sample < 800, or signals mixed |
| **Refine / reformulate** | Strong interest/trial but repeat < 20% or rating < 3.8; or contribution < 10%; or a good signal with Low feasibility |
| **Discontinue** | Trial < 3% and repeat < 12%; or rating < 3.3 and repeat < 15% |

A DTC "Scale" result means *ready for representative research* (retail-representative sensory work, pricing/conjoint research, a retail test), not ready for launch.

## 5. Deploy to GitHub Pages

1. Create a public repository, e.g. `first-sip`.
2. Upload the file as `index.html` to the root.
3. Go to **Settings → Pages**. Choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and click **Save**.
4. After about a minute the site is live at `https://<username>.github.io/first-sip/`.
5. For the interview itself, also run it locally: double-click the file. It's fully offline.

## 6. Interview demo script (≈ 2:50)

Before you start: open the file, click **⛶ Present**, then **▶ Guided Demo**, then **↺ Restart demo**. Use → to advance through the steps.

1. **Discover (0:00–0:20).** "Why buy Sparkling Ice direct when it's in every store? Not price: discovery, exclusivity, personalization and participation. Existing flavors are labeled as Sparkling Ice; anything new is clearly a hypothetical concept."
2. **Flavor Finder (0:20–0:50).** Click *Auto-fill sample answers*. "Five questions, no email. Every match explains why, and the scoring is open."
3. **Build a box (0:50–1:10).** Click *Load recommended mix & add to bag*. "Capacity and pricing update live. In the MVP, I'd lead with curated boxes; full customization comes once operations prove they can handle it."
4. **Vote (1:10–1:25).** Click *Cast a sample vote*. "Anonymous votes, intent and willingness to pay. Sample results and this session are labeled separately."
5. **Interaction → Action (1:25–1:55).** "Everything we just did, in order: quiz, preference, recommendation, box, vote. It becomes an insight and a specific next action. Live data only; the synthetic baseline is separate below."
6. **DTC Strategy (1:55–2:15).** "Retail sells Sparkling Ice; DTC discovers what's next. Three pillars, five guardrails, and a clear job for each channel."
7. **Innovation (2:15–2:30).** "Seven measures per concept. The most-voted concept gets *Refine*, because repeat is weak. And DTC fans aren't the retail population."
8. **Profitability (2:30–2:50).** "Six numbers for leadership. Then pack economics: drop the free-shipping threshold and watch the 24-pack's margin disappear. That's why we scale only on proven unit economics."

