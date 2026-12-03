# Invest Lens: investing, explained simply

A personal tool for people starting to invest. It answers three questions in plain words:

1. **What are the markets doing today, and why?**
2. **Is this price sensible?** Is a stock, ETF or commodity cheap, fairly priced or expensive, and how do we know?
3. **Is the company healthy?** Is it growing, profitable and safe, based on its own SEC filings?

There are two parts:

- **app/**: the web app (PWA), hosted on GitHub Pages.
- **worker/worker.js**: a Cloudflare Worker. It fetches SEC data and prices, and calls Claude. Your keys stay inside Cloudflare.

## What's new in v6: a professional redesign ("Quiet Ledger")
- New visual system: warm paper background, ink text, one blue for actions, and green/brick red for gains and losses. See `design/quiet-ledger.md` and `design/quiet-ledger-board.png`.
- Typography: Instrument Serif for headlines and verdicts, Instrument Sans for text, DM Mono for numbers, so figures line up like a ledger.
- A custom line-icon set replaces emoji, and flags are the only colour marks.
- Desktop: the navigation moves to the top bar. The phone keeps the bottom bar.
- Redrawn diagrams: the fear gauge, the bond **seesaw** (yield side up when yields rise), the **yield curve** as a real chart (now vs 3 months ago), a cleaner 2×2 "Right now" matrix, and thinner industry bars.
- **Build it with Claude** fixed: the Worker now asks Claude for clean structured data, and the app reads it more tolerantly. **This needs the new `worker/worker.js`.**

## What's new in v5
- **"Where money moved", now explained:** under the industry bars, **What this tells us** names the pattern. Examples: *Rotation inside tech*, *Commodity slump*, *Playing it safe*, *Lower rates helping*. Each pattern is linked to its drivers (oil, copper, rates, gold, mood).
- **Trend or new?** Each top and bottom industry shows its move this month vs the 2 months before, tagged ➡️ continuing / 🔄 new shift / ✨ fresh move.
- **"Why is this happening?"** Claude checks the month's news. Each industry also lists well-known companies (e.g. Media & internet = Meta, Google, Netflix).
- **Deep theme pages:** every theme has:
  - **How it works** (step by step)
  - **Right now**, a 2×2 reading showing which of four situations today's data puts us in (e.g. yields vs shares: growth optimism / rate pressure / rate-cut hopes / fear)
  - **Signals to watch**
  - a fixed SEC chart that uses specific phrases in annual reports and warns when a phrase is too common
- **Interest rates** adds the **bond seesaw** (yields ↑ = bond prices ↓), the **yield curve** (3-month, 5, 10 and 30-year rates; normal vs inverted), and rates shown in points (e.g. "4.31%, up 0.24 pts").
- **Your own themes:** describe any story ("Saudi tourism", "obesity drugs") and **Build it with Claude**, or create one by hand. Edit or delete anytime.
- **Your Today screen:** 📌 pin themes to Today, and choose which Today sections to show in **Settings → Customise your Today screen**.
- **Flags** now display on Windows.

## What's new in v4
- **Today, simplified and world-first:** a one-line verdict ("A quiet, mixed day"), live open/closed status for the US, Europe, China and Saudi, then the five main markets (US, US tech, Europe, China, Japan). Germany, UK, Switzerland and Ireland, and the Gulf markets, fold out underneath.
- **"Worth knowing today":** up to 4 insight cards worked out from the data:
  - the investor mood (are people buying growth or playing it safe?)
  - the biggest monthly moves and what they usually mean
  - US vs China/Europe
  - interest-rate moves, including when other markets contradict them
  - oil and what it means for Gulf budgets
  - the strongest theme
- **"Where money moved this month":** a bar chart of US industries (tech, banks, energy, healthcare…), with the plain-language takeaway.
- **Charts redrawn:** proper axis labels and no stretched text on big screens.
- **‹ Back button** on every sub-page.
- **Calmer wording:** "warm" instead of alarm-red, no "dividends" on gold, plain names instead of ticker codes.
- **New company announcements** moved to the Filings tab.
- A second round of audits by the beginner panel shaped these changes.

## v3: the dashboard
- **Market clock:** every market shows whether it's 🟢 open, 🟡 about to open or on a lunch break, or ⚪ closed. It says why ("It's Saturday in Riyadh — Tadawul trades Sunday to Thursday") and when it opens next.
- **Gulf first:** Saudi Arabia (TASI), Dubai, Abu Dhabi, Qatar and Kuwait, plus a **Gulf corner** linking oil → Aramco → the Saudi market.
- **What's behind the moves:** 9 themes (EVs and lithium, AI and chips, oil and OPEC+, Gulf growth, gold, tariffs, interest rates, power and copper, defense). Each shows its cause → effect chain, what prices say, whether companies mention it more and more in their SEC filings, and a news-based "what's driving it" from Claude.
- **Watchlist:** follow companies, Gulf stocks, ETFs or markets. A 🔔 badge appears when a company files something new.
- **New company announcements:** fresh SEC filings grouped as *Joining the stock market (IPOs)*, *Big investors (5%+ stakes)*, *Warning signs* and *Big deals*. "Is there a pattern?" asks Claude which industries keep showing up.
- The design was critiqued by a panel of three beginner-investor personas and revised (plain words, consistent colours, Gulf-first, shorter top section).

### Updating to v6
1. **Cloudflare:** Edit code → replace everything with the new `worker/worker.js` → Deploy.
2. **GitHub:** upload `app/index.html` and `app/sw.js` (+ `README.md`) → Commit.
3. Open the app and press Ctrl + Shift + R.

### Updating from v4 or v3 (Worker unchanged)
Only the app changed: upload `app/index.html` and `app/sw.js` to GitHub and commit.

### Updating from v2
1. **Cloudflare:** open the `invest-lens` Worker → **Edit code** → replace everything with the new `worker/worker.js` → **Deploy**. Your 4 settings stay as they are.
2. **GitHub:** in the repo, **Add file → Upload files**, drag in the 6 files from `app/`, then **Commit**. They replace the old ones.
3. Refresh the app. If you still see the old version, close it and reopen it.

## The screens

| Tab | What you see |
|---|---|
| **🌍 Today** | One-sentence summary of the markets. Stock markets (US, Eurozone, Germany, Switzerland, Ireland, Hong Kong, China), the fear gauge, the US 10-year bond yield, commodities and currencies. Every move gets a word: *quiet*, *normal day*, *big move*. The **"Why did markets move?"** button has Claude search today's news and explain the moves, with sources. |
| **🔍 Explore** | Search any US-listed stock, or browse by country, ETFs, commodities or indices. |
| **Stock page** | Share price with a *"$1,000 invested"* chart. **Cheap or expensive?** gives a verdict built from the company's SEC numbers (see below), with a P/E history chart and a step-by-step "how we worked this out". Below that: the **health check** (growth, profitability, cash, debt, consistency), self-explaining trend charts, what it owns vs owes, recent announcements in plain words, and every report with an **Ask AI** button. |
| **ETF / commodity / index page** | A *"$1,000 invested"* chart and **Hot or cold?**, which compares today's price with its own 1-year and 10-year history. **Why is it moving?** uses news search. **Is this price sensible?** explains supply and demand, or what the ETF holds. **SEC trend** shows how often companies mention the theme in their reports, year by year. |
| **📑 Filings** | The full-text search of all SEC filings since 2001, with "Is it rising?" trends. |

Tap any dotted word (P/E, free cash flow, 10-K…) for a plain explanation.

## How "cheap or expensive?" works (stocks)

The app uses the company's own numbers from its annual reports filed with the SEC.

1. **Price per $1 of profit (P/E).** Share price ÷ earnings per share for the last full year, adjusted for stock splits.
2. **Compared with its own history.** The P/E at the end of each past fiscal year, then today versus the middle value. More than 20% above its usual level points to pricier; more than 20% below points to cheaper.
3. **Compared with a safe bond.** The earnings yield (1 ÷ P/E) versus the US 10-year government bond. If the shares "earn" less than a risk-free bond, buyers are betting on growth.
4. **Compared with growth (PEG).** P/E ÷ yearly growth in earnings per share. Below 1 looks modest for the growth; above 2.5 looks stretched.
5. **Payback time.** How many years of profits, growing at the past rate (capped at 15%), it would take to earn back the price.
6. **Verdict.** These checks combine into: looks cheap, slightly cheap, fairly priced, slightly expensive, expensive or very expensive.
7. **Sanity checks.**
   - Cheap with a weak health check → a warning: "cheap for a reason?"
   - Expensive with strong growth → a warning that the price depends on growth continuing.
   - Loss-making companies → shown as price-to-sales instead of P/E.
   - Foreign companies reporting in RMB or EUR per share → not auto-valued, because the US ADR price isn't comparable. Claude explains instead.

**ETFs and commodities have no profits of their own**, so they get the **Hot or cold?** reading: price versus its 200-day average, its 1-year range, its 10-year range, and last year's return versus its typical yearly return.

## Setup (about 15 minutes)

### 1. Claude API key
1. Go to **console.anthropic.com** → **Billing**. Add credit and **set a monthly spend limit**.
2. Go to **API Keys** → **Create key**.
3. The "Why is it moving?" buttons use Claude's **web search**. If they return an error, make sure web search is enabled for your organization in the Claude Console settings.

### 2. Cloudflare Worker
1. Go to **dash.cloudflare.com** → **Workers & Pages** → **Create** → **Create Worker**. Name it `invest-lens` → **Deploy**.
2. **Edit code**. Delete everything, paste all of `worker/worker.js`, then **Deploy**.
3. Go to **Settings → Variables and Secrets** and add:

| Name | Type | Value |
|---|---|---|
| `ANTHROPIC_API_KEY` | Secret | your Claude key |
| `APP_TOKEN` | Secret | any long passcode you invent |
| `SEC_USER_AGENT` | Text | `Zahi Chamoun your@email.com` (the SEC requires a name and email) |
| `ALLOWED_ORIGIN` | Text | `https://zchamoun.github.io` |
| `CLAUDE_MODEL` | Text (optional) | defaults to `claude-sonnet-5-5` |

4. Opening your Worker URL in a browser should show `{"ok":true,...}`.

### 3. GitHub Pages
1. Create a repo, e.g. **`invest-lens`**.
2. Upload the **6 files inside `app/`**: `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`.
3. Go to **Settings → Pages** → *Deploy from a branch* → `main` / `(root)`.
4. The app will be at `https://zchamoun.github.io/invest-lens/`.

### 4. Connect
Open the app → **Settings**. Paste the Worker URL and your APP_TOKEN → **Save & test**. Then **Add to Home Screen**.

**Updating later:** upload the new files over the old ones. The app refreshes itself.

## Costs
- **SEC data and prices:** free. **Cloudflare:** free tier.
- **Claude:** pay per use. The cost goes up in this order:
  1. "Explain" buttons are small.
  2. "Why is it moving?" adds a few web searches.
  3. "Ask AI" on a full annual report is the largest.
- Your spend limit caps everything. Today's market explanation is saved for the day, so reopening it doesn't cost again.

## Good to know
- **Prices** come from Yahoo Finance's public chart data. It may be delayed and is unofficial: fine for personal use, but **before offering the app to the public, switch to a licensed data provider**. Only the two `/px` routes in the Worker need changing.
- **Coverage:** stocks must be US-listed (that's what the SEC covers). That includes many Chinese, German, Swiss and Irish companies. Home-market-only listings come in a later module.
- **Rules of thumb:** the verdicts are rules of thumb, made transparent so you can learn the reasoning. Markets can stay "expensive" or "cheap" for years. Check key numbers in the original filing.
- This is a research and learning tool, **not investment advice**.

## Roadmap
- **Module 2: other markets.** China (CSRC/HKEX/CNINFO), Germany, Switzerland, Ireland and EU (ESMA), plus macro data (FRED, ECB, Eurostat).
- **Module 3: geopolitics and events.** Event feed (GDELT), sanctions and tariff trackers, events mapped to sectors and companies, and tests for links with price and filing trends.
- **ETF valuation from holdings:** SEC N-PORT filings → weighted P/E of what's inside each ETF.
