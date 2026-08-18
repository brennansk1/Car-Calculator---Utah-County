# Car Calculator — Utah County

A used-car buying tool set up for **Utah County**. It scores any deal 0–100, tells you what
to offer and when to walk away, works out how long the loan should be, projects what the car
will actually cost you over the years you keep it, and pulls open safety recalls straight
from NHTSA.

Give it a few hundred listings and it becomes a market scanner: it ranks all of them and
derives each car's comparables from the others, so you stop having to find comps by hand.

Everything runs in your browser. Nothing you type leaves your machine.

---

## Start here

Open `index.html` — double-click it, or:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

No install, no build step, no server. It works offline.

Fill in four things — year, make and model, mileage, asking price — and press
**Generate report**. Everything else has a sensible default.

Financing defaults to **4.99% APR with $2,000 down**. Change both in section 03 if your
terms differ.

### "What can I afford at $X a month?"

Put an **all-in monthly budget** in section 03 — and optionally a cap on the loan payment
itself — and the report names the most expensive car that fits, at your rate and term:

> At 4.99% over 60 months with $2,000 down, the most you can spend is **$8,903** — that
> lands at $150 a month in payment and $434 all in.

The all-in figure is *cash out of your account*: payment, insurance, fuel, upkeep,
registration and inspection. It deliberately excludes depreciation — that is a real cost and
the ownership total counts it, but it is not a monthly bill.

---

## Set up for Utah County

The state is preset to **UT**, which puts local money into every number rather than a
national average:

| | |
|---|---|
| Sales tax | Utah rate, charged on the price **after** your trade-in — Utah gives the trade-in credit, which is worth real money |
| Title & registration | Utah's title fee at purchase, Utah's annual registration |
| Insurance | scaled to Utah's cost level, which runs below the national average |
| Fuel & electricity | Utah pump and residential rates |
| Emissions | Utah County's biennial test is in the running costs |
| EV surcharge | Utah's extra annual registration charge on electric vehicles |

Every one of these is an **editable default, not a fact** — confirm your own rate and change
it if it differs. The report says so where it shows them.

The search area is **Pleasant Grove (84062), Utah County**, with a 40-mile radius that
reaches Lehi, American Fork, Orem, Provo, Spanish Fork and the south end of Salt Lake
County. Only the city and its public ZIP are stored — no address. To shop somewhere else,
change `DEFAULT_STATE` and `SEARCH_AREA` near the top of `ui.js`.

---

## Shopping the whole market

The report's weakest input has always been comparables, because you have to go and find
them. Load a cohort and that problem disappears.

1. Open the **Market** section and press **Copy the prompt**. You get a complete brief,
   already filled in with Pleasant Grove, Utah County and whatever you are shopping for.
2. Hand it to an assistant with web access (Claude, or anything that can browse).
3. Paste whatever comes back into the box and press **Load these listings**.

That is the whole loop. **No listings ship with this repository** — the database is built
from your own searches, and `listings.js` / `listings.json` are git-ignored so your shopping
never ends up in version control.

The paste box is deliberately forgiving. It reads:

- a bare JSON array, or a `{"listings": […]}` object
- JSON inside a markdown code fence — which is how an assistant usually replies
- JSON with a sentence of prose either side of it
- one JSON object per line
- a CSV or TSV block with a header row

Field names are matched loosely, so `mileage`, `odometer`, `listPrice`, `link`, `modelYear`
and `sellerType` all land in the right place. Only `year`, `make`, `model`, `miles` and
`price` are required; include `url` so every ranked car links back to its listing.
**Add to what is loaded** accumulates several searches into one market and reconciles
duplicates across sites.

`AGENTS.md` is the full brief an assistant follows — worth reading if you want to tune what
it collects.

### What you get back

Every listing is scored through the same engine as the single-car report, using *your*
state, financing and driving — so the ranking answers which car is best for you, not in the
abstract. For each car it finds peers in the cohort (same model, near year and mileage,
matching title class), adjusts each peer to that car's own mileage and model year, and
prices from there. A 120,000-mile car is never valued off 40,000-mile listings.

Then: three shortlists (best overall, biggest bargains, cheapest to own), a searchable and
sortable table, cohort statistics including the market's own price-per-mile depreciation
slope, a price-against-mileage scatter, CSV export, and one click to open any listing as a
full report with its comparables carried across.

### If you prefer the command line

```bash
python3 scrape_listings.py --schema                    # what the fields are
python3 scrape_listings.py --from-json found.json --merge
python3 scrape_listings.py --from-csv export.csv
cat answer.txt | python3 scrape_listings.py --stdin
python3 scrape_listings.py --fetch <url> ...           # robots-aware, 2s between requests
```

`--fetch` extracts schema.org `Vehicle` JSON-LD — the structured data listing sites publish
so machines can read their inventory. It checks `robots.txt` per origin, refuses paths it is
disallowed from, rate-limits, and identifies itself in the User-Agent. It cannot help with
sites that render listings only in JavaScript; have the assistant read those. **Complying
with each site's terms of use is your responsibility**, and where a site offers an API,
prefer it.

---

## What it works out

| Output | How |
|---|---|
| **The bottom line** | plain language up top: open at $X, settle at $Y, walk above $Z, expect $N a month all in, and the next two or three things to do |
| **Fair value** | your comparables, adjusted for mileage against the age-expected norm, then for condition, title, accidents and owner count |
| **Negotiation ladder** | opening offer, target and walk-away, each with its out-the-door figure |
| **At signing** | the full cash picture including a trade-in and how Utah's rules move the sales tax |
| **Loan length** | every term from 24 to 84 months priced out — payment, lifetime interest, months underwater, share of take-home — with a recommendation, plus a solver for "what term gets me to $X a month" |
| **Cost of ownership** | depreciation, fuel or electricity, insurance, an age-escalating repair curve, taxes and fees, loan interest — as a total, per mile and per month |
| **Value against what you owe** | year-by-year projection that flags how long you would be underwater |
| **Coming due** | wear items on the odometer clock, with a warning when year one is front-loaded |
| **Uncertainty** | each assumption varied on its own and ranked by how much it swings the total, giving a range instead of false precision |
| **Deal score 0–100** | eight weighted components, with hard caps for structural risk |
| **Red flags** | around 25 rules, each with something concrete to do |
| **Market ranking** | every listing scored and ranked on your terms |

### The score

| Component | Max |
|---|---|
| Price vs. fair value | 30 |
| Reliability (brand baseline blended with the model-year's NHTSA complaint rate) | 18 |
| Remaining useful life | 13 |
| Mileage for its age | 8 |
| Financing | 10 |
| Cost per mile | 10 |
| Safety (NHTSA crash rating) | 6 |
| History & transparency | 5 |

**Hard caps override the arithmetic:** a branded title caps the score at 40, a major
accident at 55, under 40,000 miles of remaining life at 45, and an unrepaired safety-critical
recall at 60 until you confirm the repair.

The score is a weighted judgement, not a measurement. The weights were chosen, not
calibrated against outcomes. Use it to rank cars against each other.

---

## Where the numbers come from

**Live, free, no key needed** — NHTSA vPIC (VIN decode), NHTSA recalls, complaints and crash
ratings, and FuelEconomy.gov for EPA fuel economy.

**Optional free keys** (⚙ Sources in the page) — EIA for this week's fuel and electricity
prices, FRED for the used-car price index, Marketcheck for live comparables. Keys are kept in
your browser only and sent straight to the provider.

**Built in** — brand repair costs, reliability baselines and lifespan miles; segment
depreciation curves and insurance averages; used-vehicle APR by credit tier; state tax, fee
and cost profiles.

> **On the built-in tables:** they are a curated transcription of published figures, not a
> statistical fit, and they have not been regenerated from live sources. Run
> `python3 build_datasets.py --refresh` on a networked machine to rebuild them from EPA and
> NHTSA data, and `--check` to see how old each one is. Every table carries a provenance
> stamp, and the page marks each displayed value as live, built-in, or your own input.

Two things worth knowing about the method:

- **Comparables are asking prices.** Cars transact below ask, so comp-derived value is
  discounted before use. Without that, your walk-away number is biased high — in the
  direction that costs you money. There is a toggle if you entered real sold prices.
- **Costs are scaled by vehicle class, not just brand.** A Tundra and a Camry are both
  Toyotas and do not cost the same to keep.

---

## Accessibility

WCAG 2.1 AA contrast is **enforced by test**, not by eye: a check walks every rendered text
node, composites its background through translucent layers, and fails the build if any ratio
falls short — in both light and dark themes. Plus visible keyboard focus throughout, a skip
link, landmark roles, live regions that announce the score, `prefers-reduced-motion` support,
inline validation that explains itself, and an error boundary that keeps your inputs if
something goes wrong.

---

## Tests

```bash
node --test 'tests/*.test.js'          # engine + market, 204 tests
python3 -m pytest tests/ -v            # everything, 129 tests
```

Three layers: Node tests covering every formula, boundary and failure path in the engine and
the API client (with an injected fetch, so no network is touched); Python tests for the
dataset builder and the listing ingest; and headless-Chromium tests driving the real UI.

Playwright and Chromium are needed only for the browser layer — those tests skip cleanly
without them.

---

## Files

| File | What it is |
|---|---|
| `index.html` | the page: markup and styles |
| `ui.js` | form wiring, charts, the market section |
| `engine.js` | every formula — pure functions, no DOM, no network |
| `market.js` | cohort comparables, batch scoring, search and ranking |
| `sources.js` | the live API client |
| `data.js` | built-in benchmark data |
| `scrape_listings.py` | listing ingest and dedupe |
| `build_datasets.py` | rebuilds the benchmark tables from public sources |
| `AGENTS.md` | the brief an assistant follows when browsing for listings |
| `DESIGN.md` | the full design record, including what is known to be missing |

---

## Limitations

U.S. market only. Stated plainly:

- **The built-in tables have never been regenerated from live sources.** Do that first if the
  numbers matter to you.
- **State figures are approximate and editable.** Confirm your own rates.
- **No model-specific failure intelligence.** The complaint chart gives you component
  categories, not "this engine eats head gaskets around 90k". Mining NHTSA complaint text and
  service bulletins would close that gap and is the most valuable thing left undone.
- **Insurance is a class average** and is usually the largest single source of uncertainty in
  the total. Get a real quote.

Estimates are decision support, not an appraisal. Verify price against live listings, get a
real insurance quote, and have the car inspected before you commit. Not financial advice.
