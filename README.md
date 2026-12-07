# Byline Studio — Product Management Case Study

## Live Interactive Demo

**[Launch Byline Studio](https://soumin27.github.io/Byline-studio/)**

Explore the complete product experience:
- Content valuation and pricing recommendations
- AI licensing and creator monetization
- Article publishing and content verification
- Revenue analytics and usage tracking

**Demo instructions:** Click the green "Publish" button to unlock the Public Page and Usage & Earnings dashboard.

All transactions, users and revenue figures are simulated.
## Project Overview

Byline Studio is an interactive product management prototype designed to help independent creators value, license and monetize their written content in the AI era.

The platform demonstrates transparent content pricing, configurable AI licensing, content verification, creator monetization and revenue analytics.

This is a front-end prototype with fictional users, simulated transactions and no backend.

---
## 1. How to open the prototype

1. **Unzip** the submission: right-click the ZIP → **Extract All…** (Windows), or double-click it (Mac).
2. Open the extracted folder and find **`index.html`**.
3. Right-click `index.html` → **Open with** → **Google Chrome**. You can also drag the file onto an open Chrome window.
4. **Phone view (optional):** press **F12** (Mac: **Cmd + Option + I**), click the device-toolbar icon (phone and tablet) and choose a phone size, for example 390 px wide. The phone layout was checked this way, in Chrome's 390 px device preview.

You need no installs, no internet connection and no server. Everything (HTML, CSS and JavaScript) is in one file.

### Start from a clean state

The prototype saves its progress in the browser's local storage, so a reload keeps your place. **If you have opened the file before, click "Reset demo" (top right) twice** before following the demo. The first click arms the reset and the second click performs it.

---

## 2. Two-minute demo (from a fresh start)

The expected values below come from running these exact steps on the submitted `index.html` in Chrome.

| # | Do this | You should see |
|---|---|---|
| 1 | **Tab 1 · Write & Value** → click **Load Meera's draft** | Suggested price **₹30–₹55** per human read, **Confidence: Medium**. The suggested improvement asks you to explain how you collected your numbers. |
| 2 | Click **Insert Meera's example paragraph** | A methodology paragraph is added. The estimate rises to **₹45–₹60** with **Confidence: High**. The next suggestion asks about limitations. |
| 3 | **Tab 2 · Licence** → in *AI quotes or summarises it*, change the price from **3** to **5** | The plain-English summary says "₹5 per answer" and the JSON shows `"price": 5`. Both update straight away. |
| 4 | Click **Publish** (top right) | The status pill turns green: **"Live · v1 published …"**. |
| 5 | **Tab 3 · Public page** → click **AI view** | In the licence block, `ai_quote_or_summary` shows `"permission": "allow"` and `"price": 5`. |
| 6 | **Tab 4 · Usage & earnings** → click **Simulate AI quote (Askwell Assistant)** | The notification reads **"+₹5 · licence v1 · total ₹26,615 → ₹26,620"**. *Total earned* rises by exactly ₹5. |

### Blocking AI quoting (₹0 check)

| # | Do this | You should see |
|---|---|---|
| 7 | **Tab 2** → set *AI quotes or summarises it* to **Blocked** | A note says "Live now (v1): Allowed, paid · ₹5. Changes apply only after you republish." |
| 8 | Click **Republish as v2** → optionally edit the change note → **Publish new version** | The status shows **"Live · v2 …"**. In Tab 3, AI view now shows `"permission": "blocked"` and `"text": null`. |
| 9 | **Tab 4** → **Simulate AI quote (Askwell Assistant)** | The notification reads **"Blocked · ₹0 · licence v2 · total ₹26,620 → ₹26,620"**. The top row of *Recent activity* is "Blocked · ₹0 v2". |
| 10 | Scroll to **Who paid what** | The earlier Askwell receipts still show **₹5 under v1**. The new attempt is a separate **v2, Blocked · ₹0** row. |

> The totals above assume you did **not** click "Use ₹…" (the suggested reading price) before publishing, so the reading price stays at the default ₹40. A different reading price changes the totals, but not the +₹5 or +₹0 results.

### Other things to try

- **Keyword and duplication tests (Tab 1):** **Test: duplicate a paragraph** and **Test: repeat keywords** leave the estimate unchanged. A "Not counted" box explains what was ignored.
- **Honest low estimate (Tab 1):** **Load a thin draft** gives ₹15–₹35, Low confidence, and an "Honest read: this is worth little right now" message.
- **Integrity check (Tab 3):** edit the draft without republishing, and the public page still shows ✅ *Unchanged since publishing*. Tick **Demo: show an altered copy of the published text**, and it shows ⚠️ with *Changed: "412 kg" → "214 kg"*.
- **Dispute (Tab 4):** follow the steps in section 6.4.

---

## 3. What each screen does

| Screen | Purpose | Carries forward |
|---|---|---|
| **1 · Write & Value** | Editor with a headline, reporting date, AI-assistance declaration and article text. A live panel shows a price range per human read, a separate confidence level, four scored dimensions, the evidence found, one next improvement, and what was not counted. | Draft text, reporting date, AI declaration, suggested reading price |
| **2 · Licence** | Four presets and four uses (person reads, AI quotes or summarises, AI training, republish or remix). Each use can be set to *Allow (paid)*, *Free*, *Ask first* or *Blocked*, with an editable price. The plain-English summary and the JSON are generated from the same settings object. | Draft licence terms |
| **3 · Public page** | What a buyer sees: preview, author, publication and reporting dates, declared AI assistance, prices and terms, integrity check and version history. Also has a **Reader view / AI view** toggle. | Shows only the **published snapshot**, never the live draft |
| **4 · Usage & earnings** | A simulated month of usage. Shows total, held and available earnings, the people-versus-AI split, daily earnings, the breakdown by use, receipts, requests awaiting approval, derivative payouts, reports, and recent activity. | Uses the **published** terms |

---

## 4. Valuation logic (screen 1)

The estimate is rule-based and runs in the browser. It does not call an AI model. It reacts to the text as it changes, about 250 ms after typing stops.

### 4.1 Cleaning the text before scoring

1. **Splitting:** the text is split into sentences at `.`, `!`, `?` or a closing quote followed by a space, and at line breaks. Each sentence is normalised: lower-cased, with everything except letters, digits, `₹` and `%` turned into spaces.
2. **Repeated sentences are dropped.** Only the first copy of each normalised sentence is kept, so pasting a paragraph twice adds nothing.
3. **Repetitive lines are dropped.** A sentence with 6 or more words, of which fewer than half are distinct, is ignored entirely. Keyword lists such as `food waste canteen trending, food waste canteen trending, …` fall into this group.
4. **Repeated words are capped.** Common words (a stop-word list) and words shorter than 3 letters always count. **Every other word counts only for its first 3 uses.** The panel lists any word used 8 or more times as "not counted beyond 3 uses".
5. **Topic demand uses distinct terms.** A topic matches on how many *different* keywords appear, not how often they repeat (see 4.4).

### 4.2 Evidence signals (each capped)

These signals are counted over the cleaned sentences.

| Signal | What it looks for | Cap |
|---|---|---|
| First-hand observation | Sentences with "I/we" + weighed, measured, counted, visited, logged, observed, recorded, interviewed, tracked, surveyed, sampled, photographed, timed or watched | 3 |
| Specific figures | Distinct numbers with a unit (kg, g/grams, litres, tonnes, plates, meals, servings, %, per cent) or a ₹ amount | 5 |
| Described method | "method/methodology", "each/every day/evening/afternoon/morning at", "scale", "logged both/each/them/it/the", "sampled" | 2 |
| Comparison | "compared with/to", "twice/three times/half as", "more/less/higher/lower/fewer than", "versus", "vs" | 3 |
| Stated limitations | "limitation(s)", "caveat(s)", "may over/underestimate", "does/did not include/cover", "couldn't", "not representative", "small sample", "measured only" | 2 |
| Named quote | A sentence containing a quotation mark **and** "said", "says", "told" or "according to" | 3 |

### 4.3 Dimension scores (0–100)

| Dimension | Formula |
|---|---|
| **Original reporting** | `min(100, 18 × first-hand + 10 × quotes + 6 × figures)` |
| **Depth** | `round(40 × (1 − e^(−counted words / 300)) + 12 × method + 8 × comparisons + 12 × min(limitations, 1))` |
| **Timeliness** | Days since the reporting date entered in the editor. **0–3 days → 100.** After that: `max(15, round(100 × e^(−(days − 3) / 21)))`. A future date is treated as today. |
| **Topic demand** | The index of the best-matching topic in the fictional table below |

The length term in Depth flattens out as the piece grows, so padding pays less and less.

### 4.4 Topic-demand table (**fictional demo data**)

A topic matches only when **at least 2 distinct** of its terms appear. The topic with the most distinct matches wins. If no topic matches, the general index of **35** is used.

| Topic | Index | Trend label | Example terms |
|---|---|---|---|
| Campus food & canteens | 78 | rising this term | canteen(s), food waste, leftovers, rice, mess, hostel(s), meals, discarded, bins, kitchen |
| Student housing & rent | 61 | steady | rent, landlord, accommodation, pg, deposit, lease, hostel fees |
| Exams & results | 55 | seasonal | exam(s), results, marks, syllabus, invigilator |
| City transport | 47 | steady | bus, metro, commute, traffic, fare, autorickshaw |
| Phone reviews | 34 | crowded topic | smartphone, battery, camera, processor, charging, display |

### 4.5 Overall score and price range [assumption]

```
score     = 0.35 × Original + 0.30 × Depth + 0.15 × Timeliness + 0.20 × Demand
mid price = ₹5 + ₹70 × (score / 100)^1.2
spread    = ±15 % (High confidence) · ±30 % (Medium) · ±45 % (Low)
low       = round to nearest ₹5 of mid × (1 − spread), minimum ₹5
high      = max(low + ₹5, round to nearest ₹5 of mid × (1 + spread))
```

The range is a suggested price **per human read**.

### 4.6 Confidence (kept separate from price)

Confidence measures **how much evidence the estimate rests on**, not how high the price is. Lower confidence only widens the range.

| Points come from | Points |
|---|---|
| Counted words ≥ 400 / ≥ 180 | 2 / 1 |
| Evidence types present (out of the 6 in 4.2) ≥ 5 / ≥ 3 | 2 / 1 |
| A topic matched | 1 |

**4–5 points = High · 2–3 = Medium · 0–1 = Low.**

Below **80 counted words**, no price is shown; the panel says "Too early to estimate".

### 4.7 Honest feedback and one suggestion

- If the score is **below 40**, a red box says the piece is "worth little right now" and names up to three gaps, for example no measurement of your own or no named sources.
- The panel gives exactly **one** next improvement, picked in this order: first-hand measurement → method → limitations → comparison → named quote → depth (if counted words < 260) → timing.
- The **Insert Meera's example paragraph** button appears only when the matching sample paragraph isn't already in the draft.
- The panel says the suggestion is "likely to raise the estimate" and **promises no exact rupee increase**.
- The panel states that the estimate **does not fact-check claims or check for plagiarism**.

---

## 5. Licensing and publishing (screens 2 and 3)

### 5.1 Permissions

| Mode | Meaning | What a use earns |
|---|---|---|
| Allow (paid) | Use is allowed at the set price | Price × uses |
| Free | Use is allowed at no charge | ₹0, recorded as "Free" |
| Ask first | The buyer must request it; the price shown is the asking price | ₹0 until the creator clicks **Approve & charge** |
| Blocked | Not allowed | ₹0, recorded as a blocked attempt |

If a use is set to Allow with a ₹0 price, the screen suggests choosing *Free* to make that explicit.

### 5.2 Default prices and presets [assumption]

| Use | Unit | *Open & paid* (default) |
|---|---|---|
| A person reads it | per read | Allow · ₹40 |
| AI quotes or summarises it | per answer (credit + link required, max 60 quoted words in JSON) | Allow · ₹3 |
| AI company trains a model on it | one-time, per model builder | Ask first · ₹8,000 |
| Someone republishes or remixes it | per new work | Allow · ₹500 + 25 % of what the new work earns |

The other presets are:
- **Readers only:** quoting and training blocked; remix is ask-first.
- **Free to read, AI pays:** reading free; quoting ₹3; training ask-first.
- **Protect from AI:** quoting and training blocked.

**Why training costs more than quoting.** A quote is a small slice inside one answer. It comes with credit and a link, is paid every time it happens, and can be switched off later. Training has a much broader scope. The whole piece becomes part of a model permanently, can't be withdrawn, and can shape countless future answers that never send readers back to the creator. So training is priced as a high, one-time, ask-first fee.

### 5.3 Machine-readable terms

The JSON has these fields: `schema`, `work_id`, `licence_version`, `status`, `effective_from`, `currency` (INR), a `uses` array, `attribution` and `receipts`.

Each entry in `uses` contains:
- the use and its permission (`allow`, `allow_free`, `ask_first` or `blocked`)
- `price` or `asking_price`, and the unit
- for quoting: the conditions (credit, link, a 60-word limit)
- for remixing: `revenue_share_percent`
- for ask-first training: a request URL

URLs use the reserved `byline.example` domain.

### 5.4 Publishing and versioning

- **Publish** saves a **snapshot**: the title, text, reporting date, AI declaration, a deep copy of the licence terms, the version number, the publish time and a change note. Republishing asks for the change note, which is shown publicly.
- The **Reader view, AI view and usage simulator all read the latest snapshot**. Editing the draft or its terms changes nothing public until you republish. While they differ, the header pill says "draft has unpublished changes".
- The **Licence screen** shows "Live now (vN): …" under any use whose draft settings differ from the published ones.
- **Corrections:** republishing creates a new version. The public page shows a "Version N: corrected by the author" badge, the change note and the full version history with each version's fingerprint. This makes a correction an open change rather than a hidden one.

### 5.5 Integrity check

- At publish time, the prototype computes a **SHA-256 fingerprint** of a canonical JSON string containing the author ID, title, text, AI declaration, reporting date, publish time and version number.
- SHA-256 is implemented in plain JavaScript inside `index.html`, so it works when the file is opened directly from disk. During development it was checked against the standard test value for `"abc"`.
- Each time the public page is shown, it **recomputes** the fingerprint of the text being displayed and compares the two:
  - **Match:** ✅ "Unchanged since publishing", with the date and version.
  - **Mismatch:** ⚠️ "This copy has changed since publishing", showing which words changed.
- The **demo altered copy** reverses the digits of the first "N kg" figure (412 kg → 214 kg). If the number reads the same reversed, it adds 7 instead.
- Buyers see a plain sentence. The full hashes are under *Technical details*.
- The creator's "Verified creator" badge is labelled **demo identity**. No real identity verification happens.

---

## 6. Usage and earnings simulation (screen 4)

### 6.1 The simulated month [fictional data]

- The month is generated **once, at the first publish**, using the **v1 terms**. It is deterministic: a seeded random generator (mulberry32, seed `20261123`) produces the same activity every time for the same terms.
- It is labelled as the first 30 days after publishing. **Republishing does not regenerate it.**

| Activity | Rule [assumption] |
|---|---|
| Individual readers | `round(36 × e^(−(day−1)/7) + 4 + random × 4)` reads per day. High at launch, then fading. |
| Named reader groups | Coastline Policy Institute (team): 12 reads on day 4 · Kaveri Student Union: 6 on day 9 · Annapurna Food Bank (NGO): 3 on day 17 |
| Askwell Assistant (AI) | `round(12 + random × 8 + 0.5 × day)` quotes per day. Grows over the month. |
| Lumen Search (AI) | `round(6 + random × 6 + (5 after day 10))` quotes per day |
| Northwind Models (AI) | One training request on day 12 |

Each use is handled by its v1 mode: paid, free, pending (ask first) or blocked.

The **Simulate AI quote** and **Simulate reader purchase** buttons, and the **Read the full piece** button on the public page, add new events to day 30. These new events use the **currently published** terms and version.

### 6.2 Versioned receipts

- Every event stores its licence version, the price per use, the number of uses, its status, the amount, any held amount and any refunded amount.
- **Who paid what** groups receipts by buyer, use, version, price and status. Old receipts keep the price they were bought under. After the quote price changes or quoting is blocked, the v1 rows stay at their v1 price and new uses appear as separate v2 rows.
- **Ask-first requests** appear under *Waiting for your decision*. **Approve & charge** charges the asking price from the request's own licence version and records it on day 30. **Decline** records ₹0.

### 6.3 Derivative works and payouts [fictional data and assumption]

If remixing was *Allow* under v1, each derivative pays the licence fee on its fee day. It then pays its revenue share on day 30, worked out as:

```
payout to creator = (units sold × derivative's own unit price) × revenue share %
```

With the default 25 % share:

| Derivative | Maker | Fee day | Its earnings | 25 % share | + fee | To Meera |
|---|---|---|---|---|---|---|
| Hindi translation | Pratibha Translations | 6 | 120 paid reads × ₹15 = ₹1,800 | ₹450 | ₹500 | **₹950** |
| 90-second explainer clip | Campus Lens | 11 | 16,000 ad views × ₹0.15 = ₹2,400 | ₹600 | ₹500 | **₹1,100** |
| Newsletter summary | The Weekly Plate | 15 | 400 paid opens × ₹2 = ₹800 | ₹200 | ₹500 | **₹700** |

If remixing was not *Allow* under v1:
- **Ask first:** the fee is pending and no share is paid. Approving charges the fee only; the card says the share starts once the new work earns money.
- **Free:** ₹0 fee and no share.
- **Blocked:** the attempt is logged at ₹0.

### 6.4 Fake-content reports: hold and release [policy assumption]

Two fictional reports are seeded:

- **R-0388**, from an anonymous reader, claims the article is AI-generated. It is already **dismissed**: the author's declaration matches the version history, and no evidence was supplied.
- **R-0417**, from Riverside Canteen Management, disputes the 18 kg/day figure. It is **under initial review, and payouts continue as normal**. A notice also appears on the public page, and the article stays available.

**Lifecycle**

1. **Initial review.** Payouts are not affected.
2. **Demo reviewer → "Reporter adds evidence".** The reporter supplies delivery logs that contradict a key figure. A **temporary hold** starts, and its reason is shown. **30 % of each *future* payout for this article** is held, including requests approved after the hold starts. Money earned earlier is not touched.
3. **The creator responds.** They write a response, can attach a demo weigh-in log and bin photos, and send it; it is added to the report's history. They can also start a correction with **Publish a correction…**.
4. **A demo reviewer resolves the report:**
   - **Dismiss report:** all held money is released.
   - **Resolve by correction:** all held money is released. This option is enabled only after a newer version has been published.
   - **Uphold report:** the held money is refunded to buyers. Earlier earnings stay with the creator, and future payouts return to normal.

**How the totals relate**
- **Total earned** = all paid amounts minus any refunds.
- **Held during review** is shown separately.
- **Available to you** = total minus held.

A held payout still raises *Total earned* by its full amount. For example, during a hold a ₹40 read adds ₹40 to the total and ₹12 to *Held*.

### 6.5 Earnings over time

- A stacked daily bar chart splits **People** (green) from **AI systems** (indigo). It has a legend and per-day tooltips.
- A summary line compares Week 1 with the last 7 days.
- The two chart colours were checked for colour-blind separation and contrast during development.

### 6.6 Why prices for different uses differ [assumption]

- **A read** gives one person full access to the piece.
- **A quote** is a small slice inside one answer, so it is cheap per use but happens far more often.
- **Training** is broad and permanent, so it is a high one-time price.
- **A remix** creates a new work, so it pays a fee plus a share of what that work earns.

---

## 7. Known limitations

- The valuation is **pattern-based**. It rewards the language of evidence, such as "I weighed", but cannot tell whether a claim is true. A determined user could write fake evidence sentences. Real verification is out of scope.
- Topic demand comes from a small **fictional** table, not live data.
- There is one creator and one article. The policy that a hold affects **only the reported article** is stated in the interface, but it can't be demonstrated with a second article.
- The month is a projection labelled "Day 1–30". It is not tied to calendar dates.
- State is kept in the browser's `localStorage` (key `byline-studio-demo-v3`). Clearing browser data or using a different browser starts fresh.
- No real payments, accounts, identity checks or backend.
- Stretch features (back catalogue, derivative map, real LLM calls) were **deliberately deferred** so the four required screens could work end to end.

---

## 8. Tools and credits

| Tool | Used for |
|---|---|
| **Claude** (Anthropic) | Generated the prototype (`index.html`: HTML, CSS and JavaScript, including the valuation engine, licence builder, SHA-256 integrity check and usage simulation). Also drafted the one-page product spec and this README. Wrote and built the product note (`Byline_Studio_Product_Note.pdf`, generated with the ReportLab Python library). Built the presentation (`Byline_Studio_Presentation.pptx`, generated with the PptxGenJS library). The deck uses my own Chrome screenshots of the prototype, cropped, plus two captures (AI view and Usage & earnings) that Claude rendered from the same `index.html`. During development it ran automated checks of the prototype in headless Google Chrome (via Playwright), at desktop and 390 px phone widths, and checked the chart colours with a colour-accessibility script. ReportLab, PptxGenJS, Playwright and the colour script were used only to build or test these files; none of them is part of the prototype. |
| **ChatGPT** (OpenAI) | Reviewing the brief, product guidance, and interpreting my test screenshots. |

**Libraries:** none. The prototype uses no frameworks, CDNs, web fonts or external files. The fonts are the system fonts already on the device. The SHA-256 function and the seeded random generator (mulberry32) are short implementations written directly in `index.html`.

---

## 9. Submission contents

```
<submission>.zip
├── index.html                          ← the prototype (open in Chrome)
├── README.md                           ← this file
├── Byline_Studio_Product_Note.pdf      ← two-page product note: answers to the brief's eight design questions
└── Byline_Studio_Presentation.pptx     ← six-slide presentation with a live-demo click path
```

