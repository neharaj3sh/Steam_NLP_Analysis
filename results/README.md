# Results

This page shows the saved results directly on GitHub. For all 23 output files, [download the full results ZIP](https://github.com/neharaj3sh/Steam_NLP_Analysis/releases/download/v1.0.0/steam_all_results.zip). You can also [view the analysis notebook](../Steam_NLP_Analysis.ipynb) or [explore Patchnote](https://patchnote-review-lab.vercel.app/).

**Sample:** 96,060 English-language reviews from 982 games with usable text. The collection targeted 1,000 Steam Top Sellers and up to 100 English reviews per game.

## Review sentiment

| TextBlob label | Reviews | Share of all reviews |
| --- | ---: | ---: |
| Positive | 60,949 | 63.4% |
| Neutral | 16,581 | 17.3% |
| Negative | 18,530 | 19.3% |

These are labels inferred from review text, not Steam recommendation votes. Source: `overall_sentiment_counts.csv`.

## Technical issues

**4,569 reviews (4.8%)** matched at least one issue keyword. Bugs were the most frequently flagged issue. “Unplayable” had the highest share of negative reviews, making it a useful category to investigate despite its lower volume.

| Issue family | Reviews that mention it | Negative share within that family |
| --- | ---: | ---: |
| Bugs | 2,215 | 32.6% |
| Crashes | 1,265 | 43.4% |
| Unplayable | 425 | 72.7% |
| Lag | 392 | 38.0% |
| Glitches | 373 | 35.1% |
| Stutter | 292 | 44.5% |
| Errors | 240 | 39.2% |
| Freezes | 219 | 44.3% |
| Disconnects | 109 | 41.3% |

One review can mention multiple issues, so the row counts do not add up to 4,569. Keyword matches are leads to review, not confirmed defects. Source: `issue_family_summary.csv`.

## What players talk about

| Review topic | Matching reviews | Negative share among matching reviews |
| --- | ---: | ---: |
| Gameplay & design | 18,386 | 22.5% |
| Story & characters | 13,768 | 17.4% |
| Price & value | 9,866 | 25.8% |
| Graphics & audio | 9,297 | 13.3% |
| Bugs & stability | 4,671 | 40.2% |

These are selected topics from the nine in `aspect_summary.csv`. One review can match several topics. The sentiment label applies to the whole review, not to the topic in isolation.

## Game issue clusters

K-means grouped **967 games with at least 20 reviews each**. Two clusters scored highest among the tested choices (silhouette: **0.526**).

| Group | Games | Average share of flagged reviews per game |
| --- | ---: | ---: |
| Lower issue mentions | 837 | 3.27% |
| Higher issue mentions | 130 | 14.67% |

These are averages of each game's own issue share, not percentages of all reviews. Sources: `feedback_cluster_profiles.csv` and `feedback_cluster_model_scores.csv`.

For game-level numbers, start with `per_game_issue_priorities.csv` and `error_keyword_stats_per_appid.csv` in the ZIP, then use Patchnote to read the underlying examples. The dataset is a sample, not a count of all Steam reviews or a measure of verified defects.
