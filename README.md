# Clash Royale Battle Analytics: Card Win Rates & Elixir Cost Analysis

## Problem / Question

Which cards really win the most? And does the average elixir cost of a deck (cheap vs. expensive) meaningfully impact the chance of winning? Rather than relying on community opinion or "meta" card rumours, this analysis uses actual battle results to determine what the data actually shows.

## Dataset

The data is from Kaggle's [Clash Royale Season 18 Ladder Dataset](https://www.kaggle.com/datasets/bwandowando/clash-royale-season-18-dec-0320-dataset), which has over 37 million ranked ladder matches. Due to the size of the complete dataset, which is too large to process locally, a file containing a single day's data (~200,000 matches) was used as a representative sample for this project.

The raw data has 74 columns for winner and loser stats — cards used, card levels, elixir average, crowns earned, trophy changes, and more. Each row of the data is one battle. The data was trimmed down to the columns actually needed for this analysis: each player's 8-card deck, average elixir cost, and crown count.

## Methodology

The match records in the Clash Royale Season 18 dataset were processed using a reproducible data pipeline, built in Python with pandas, to analyse card performance and balance on the competitive ladder.

**Data collection and initial examination**

The full archive is 1.83GB, so to avoid bandwidth issues, 200,000 ladder matches were sampled directly from a remote Kaggle environment (`cr_sample.csv`). The `CardMasterListSeason18` metadata table was also pulled, which maps raw numeric card IDs to their canonical in-game names. Initial checks of dataset dimensions, column datatypes, and summary statistics confirmed that the core match structures were preserved.

**Data cleaning and feature selection**

The raw match log had 74 attributes, most of which were irrelevant to card-level outcomes. The feature space was reduced to key operational variables: lists of winner and loser cards, average elixir costs, crown counts, and battle timestamps. These fields contained no missing values but did include 3,607 duplicate match entries (~1.8% of the sample), which were subsequently removed.

**Type parsing and relational reshaping**

Exporting list-like arrays to CSV converts them into string representations of Python lists. The serialized string representations in the winner and loser `cards.list` columns were parsed back into real Python lists using `ast.literal_eval()`.

Because each battle outcome is tied to an eight-card deck rather than an individual card, the data was reshaped into a long format:

- Each 8-card array was unnested (exploded) so every card occupied an individual row labelled with its corresponding match outcome (win or loss).
- Winner and loser instances were merged into a single two-column table with only `card_id` and `result`.

**Normalization, filtering, and aggregation**

The compiled dataset was aggregated by card ID, and win/loss frequencies were cross-tabulated. Win rates were computed as:

```
win_rate = wins / (wins + losses)
```

To prevent low-frequency cards from skewing the rankings through small-sample variance, a minimum sample threshold of 500 matches was applied. Finally, the resulting win-rate table was joined with the card master list to populate display names.

## Findings

### Finding 1: Win Rates of Cards

Cards with fewer than 500 total matches were filtered out (to avoid misleading results from small sample sizes). The top-performing cards by win rate were:

| Card | Win Rate | Total Matches |
|---|---|---|
| Electro Spirit | 55.97% | 5,301 |
| Goblin Cage | 55.52% | 9,237 |
| Skeleton Dragons | 55.20% | 10,120 |
| Hunter | 54.71% | 23,465 |
| Barbarian Barrel | 54.19% | 37,011 |

![Top 10 cards by win rate](/kaggle/working/win_rate_chart.png)

The sample-size filter made a big difference here — without it, many cards reported artificially high win rates (even as high as 100%) largely because they only appeared in a handful of games. This filter ensures the leaderboard only reflects cards with a sufficient number of games to be statistically reliable.

### Finding 2: Elixir Cost vs. Win Outcome

The average difference between the winner's elixir average and the loser's elixir average (winner elixir − loser elixir) was -0.02 — essentially zero — with a distribution roughly symmetric around zero, ranging from -4 to +4.1.

![Distribution of elixir difference between winner and loser](/kaggle/working/elixir_diff_histogram.png)

This indicates that deck elixir cost alone is a poor predictor of winning — low-cost "cycle" decks and high-cost heavy decks won at roughly equal rates overall. Other factors (card synergy, player skill, specific card win rates) likely matter more than the raw cost of the deck.

## Tools Used

- Python
- pandas
- Matplotlib
- Kaggle Notebooks (for handling the large dataset without local downloads)

## How to Reproduce

1. Download a single day's match file from the [Clash Royale Season 18 Ladder Dataset](https://www.kaggle.com/datasets/bwandowando/clash-royale-season-18-dec-0320-dataset) on Kaggle (or use a Kaggle Notebook to sample it directly)
2. Also download `CardMasterListSeason18` from the same dataset for card names
3. Run `Clash_Royale_Dataset_Analysis.ipynb` — all cleaning, transformation, and analysis steps are included in order

## What I'd Explore Next

- Win rates for specific card combinations/pairs, not just individual cards
- Whether the meta shifts across different trophy ranges (low vs. high-level play)
"Add README"
