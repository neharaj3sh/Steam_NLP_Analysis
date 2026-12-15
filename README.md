# Steam NLP Analysis

An end-to-end analysis of Steam game reviews built around a developer question: **Which recurring player complaints should we investigate first?** The saved run analyzed **96,060 English-language reviews across 982 games** with usable text, from 1,000 Steam Top Sellers targeted.

**[Browse the results](results/)** · **[View the analysis notebook](Steam_NLP_Analysis.ipynb)** · **[Download the results](https://github.com/neharaj3sh/Steam_NLP_Analysis/releases/download/v1.0.0/steam_all_results.zip)** · **[Open Patchnote](https://patchnote-review-lab.vercel.app/)**

## Patchnote: interactive dashboard

**[Open Patchnote on Vercel](https://patchnote-review-lab.vercel.app/)**

- **Portfolio overview:** See the sentiment split, common issue categories, and frequently discussed topics.
- **Leaderboards and hotspots:** Compare the most and least positively reviewed games in the sample. Use the issue rankings to decide which titles to investigate. The dashboard leaderboards require at least 30 sampled reviews per game.
- **Game view:** Select a title and filter review examples by sentiment or issue family. Open **Methodology** for definitions and limits.

Patchnote is hosted separately; you do not need to run the analysis to use it.

## What the notebook does

| Stage | What it does |
| --- | --- |
| Collect | Discovers games in the regional Steam Top Sellers list, records available prices and metadata, and targets up to 100 English reviews per game. It tries the Steam review API first and Steam Community pages when the API returns no usable text. |
| Clean | Drops blank reviews and duplicate IDs within each game. Keeps the original text alongside a normalized version. The cleaner removes URLs and markup, normalizes words, and keeps negation such as “not.” |
| Explore and score sentiment | Uses TextBlob on original text for positive, neutral, and negative labels. The notebook also explores review length, tags, frequent terms, and TF-IDF. VADER is a secondary check in the notebook, not the primary result in the archive. |
| Compare language and topics | Uses weighted log-odds to contrast words in positive and negative reviews. Keyword rules identify topics such as gameplay, performance, bugs, story, and price. A review can match more than one topic. |
| Find issue hotspots | Flags terms for bugs, crashes, lag, freezes, and other issue families. Aggregates counts and shares per game, then uses K-means to group games with similar issue profiles. Games need at least 20 reviews for clustering; the notebook tests two to six clusters and uses PCA to visualize the result. Regional price clustering is separate. |
| Export | Saves review-level data, game summaries, and supporting tables. Interactive notebook controls also make it possible to explore an individual title. |

## What the saved run found

- **Sentiment:** 60,949 positive reviews (63.4%), 18,530 negative (19.3%), and 16,581 neutral (17.3%). These are TextBlob labels, not Steam thumbs-up or thumbs-down votes.
- **Technical issues:** 4,569 reviews (4.8%) matched an issue term. Bugs were the most common family (2,215 reviews). About 73% of the 425 reviews flagged for “unplayable” were negative.
- **Clustering:** Two clusters gave the highest silhouette score (0.526) among the choices tested. The higher-issue cluster had 130 games and averaged **14.7% issue-flagged reviews per game**, compared with **3.3%** across the other 837 games.

## Download and explore the results

**[Download steam_all_results.zip](https://github.com/neharaj3sh/Steam_NLP_Analysis/releases/download/v1.0.0/steam_all_results.zip)** from this repository’s v1.0.0 GitHub Release. The archive contains 23 files. Start with these:

| Files | Use them to… |
| --- | --- |
| `sample_details.json` | Check the sample size, collection settings, and matching rules. |
| `steam_all_game_reviews.csv` and `reviews_with_error_sentiment.csv` | Compare raw reviews with the enriched table, including cleaned text, sentiment labels, issue flags, and topic matches. |
| `steam_games.csv` and `top_steam_games_fixed.csv` | Review game metadata and the collected coverage per title. |
| `overall_sentiment_counts.csv`, `aspect_summary.csv`, and `issue_family_summary.csv` | See the headline sentiment and issue breakdowns. |
| `error_keyword_stats_per_appid.csv` and `per_game_issue_priorities.csv` | Find which issues to inspect first for a particular game. |
| `feedback_cluster_profiles.csv` and `feedback_cluster_model_scores.csv` | Compare cluster profiles and see why two clusters were selected. |

Open the CSVs in Excel, pandas, or another analysis tool. The results describe a snapshot of sampled English reviews, not all Steam players or all reviews for a game. A keyword match is a lead to investigate, not a confirmed bug. Review text comes from Steam users; this project does not claim ownership of it.

**Data sources:** [Steam Store Top Sellers](https://store.steampowered.com/search/?filter=topsellers), [Steam review API](https://partner.steamgames.com/doc/store/getreviews), and [Steam Community](https://steamcommunity.com/).
