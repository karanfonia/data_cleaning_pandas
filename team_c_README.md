# Shark Stats: Shark Trading Cards
**Real sharks. Real facts.**

Ironhack Data Analytics, Quest: Shark Attacks (Team C)

## Team
| Person | Columns cleaned |
|---|---|
| Maresa | Type, Location / Brainstorming |
| Tony | Country, State / Notebook Compilation |
| Michael | Fatal Y/N, Species / card stats, card and slide design |
| Karan | Activity, Injury/ presentation script |

## The idea
We were asked to clean the Global Shark Attack File and pitch a business idea based on it.
Instead of another set of charts, we turned our cleaned data into a product:
shark trading cards for kids aged 7–12, where every stat on every card is real.

## The data
- Source: `Shark_atacks_file.xls` (Global Shark Attack File)
- 7,125 records, 23 columns
- Exported clean file: `sharks_clean.csv` (7,125 rows, 19 columns, no records lost)

## How we cleaned it
- **Type (Maresa):** 15 messy labels (e.g. "UNprovoked", " Provoked", "?") mapped to 4: Unprovoked, Provoked, Unconfirmed, N/A.
- **Location (Maresa):** split into beach, US county and an offshore flag; fixed typos with a manual list (e.g. Jacksonvlle → Jacksonville) plus fuzzy matching.
- **Country / State (Tony):** stripped, lowercased, removed "?"; 20 state fixes (e.g. nsw → new south wales); found the attack hotspots.
- **Fatal Y/N (Mike):** standardised to Y / N / UNKNOWN (e.g. "Y X 2" → Y, "NQ" → N, empty → UNKNOWN).
- **Species (Mike):** free text grouped into 17 groups in `species_clean` (e.g. raggedtooth, grey nurse and sand tiger → Sandtiger Shark).
- **Activity / Injury (Karan):** activities grouped into 12 categories; injuries grouped by body area.

## Key findings
- About 23% of attacks with a known outcome were fatal.
- The Great White has the most attacks (726), but the Tiger Shark has the highest fatal rate of the named sharks (27.8%).
- Blacktip (135 attacks) and Nurse (73) have no recorded deaths.
- Surfboard sports and swimming account for the highest number of recorded incidents, and swimming is associated with higher fatality rates among recorded incidents.
- Provoked attacks are mostly linked to fishing and rarely fatal.
- Unprovoked encounters are associated with higher proportions of lower-body and torso injuries and fatal outcomes.
- Unknown species has the highest fatal rate (32.4%), but most of those records are old. From 2001 onwards it's about 10%.

## From data to cards
We made 7 cards: Great White, Tiger, Bull, Oceanic Whitetip, Blacktip, Nurse and The Phantom (the unidentified sharks).
Each card has five stats, all calculated in the notebook ("Card stats" section):
- **Recorded attacks:** count per species
- **Fatal rate:** % fatal, from attacks with a known outcome
- **Home turf:** most common country
- **Favourite target:** most common activity
- **Provoked %:** share of provoked attacks

Our data has 14 named species, so 8 more cards are ready for future packs.

## Business model
- Card packs sold in aquariums, surf shops and beach towns
- School kits for learning with real data
- Yearly updates: new data, new cards every year

## How we used AI
- **Pitch brainstorming:** deciding on the pitch took us a long time. We used Claude to brainstorm,
  and it gave us many directions, a lot of which were off target. We pushed back,
  narrowed it down and chose the trading card idea ourselves.
- **Design:** card and slide images were made with ChatGPT from prompts we built with Claude and filtered through Michael.
  All text and layout were added by us in Google Slides.
- All data cleaning decisions are our own.

## Files
- `team_c_sharks_combined.ipynb`: full cleaning, findings and card stats
- `Shark_atacks_file.xls`: original data
- `https://docs.google.com/presentation/d/12IXJ6DCNAS-hzvMaQaLOsN-8oG5SYSoX27701dVyScQ/edit?usp=sharing`: our presentation
- `cards/`: the 7 trading cards (fronts and backs) and the collect-them-all teaser

## How to run
Put `sharks_combined.ipynb` and `Shark_atacks_file.xls` in the same folder, then Kernel → Restart & Run All.
