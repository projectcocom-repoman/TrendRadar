# Core Algorithms

This document provides an in-depth analysis of the three most interesting algorithms in the TrendRadar codebase: the news weighting algorithm, the keyword matching logic, and the trend detection mechanism.

## 1. News Weighting Algorithm

The `calculate_news_weight` function in `main.py` is central to TrendRadar's ability to surface relevant content. It assigns a numerical score to each news item based on a combination of its rank, appearance frequency, and "hotness."

### Pseudocode

```
function calculate_news_weight(news_item):
  // 1. Rank Weight (60% contribution)
  //    - Scores are inverted: rank 1 = 10 points, rank 10 = 1 point.
  rank_scores = []
  for each rank in news_item.ranks:
    score = 11 - min(rank, 10)
    add score to rank_scores

  average_rank_score = average(rank_scores)

  // 2. Frequency Weight (30% contribution)
  //    - Capped at 10 appearances to avoid runaway scores.
  frequency_score = min(news_item.count, 10) * 10

  // 3. Hotness Weight (10% contribution)
  //    - "Hotness" is defined by how often an item appears in a top-ranked position.
  high_rank_count = count where rank in news_item.ranks <= RANK_THRESHOLD
  hotness_ratio = high_rank_count / total number of ranks
  hotness_score = hotness_ratio * 100

  // 4. Final Weighted Score
  total_weight = (average_rank_score * 0.6) +
                 (frequency_score * 0.3) +
                 (hotness_score * 0.1)

  return total_weight
```

### Complexity Analysis

- **Time Complexity**: `O(R)`, where `R` is the number of times a news item has been ranked. The algorithm iterates through the list of ranks once.
- **Space Complexity**: `O(R)` to store the `rank_scores`.

## 2. Keyword Matching Algorithm

The `matches_word_groups` function determines if a news title is relevant to the user's configured interests. It supports a flexible syntax including normal words, required words (`+`), and filter words (`!`).

### Pseudocode

```
function matches_word_groups(title, word_groups, filter_words):
  title_lower = lowercase(title)

  // 1. Global Filter Words
  //    - If any filter word is present, the title is immediately rejected.
  for each word in filter_words:
    if lowercase(word) is in title_lower:
      return False

  // 2. Word Group Matching
  //    - The title must match at least one group's rules.
  for each group in word_groups:
    // 2a. Required Words (+)
    //     - All required words in the group must be present.
    all_required_present = True
    for each req_word in group.required_words:
      if lowercase(req_word) is not in title_lower:
        all_required_present = False
        break
    if not all_required_present:
      continue // Try next group

    // 2b. Normal Words
    //     - At least one normal word must be present.
    any_normal_present = False
    if group.normal_words is not empty:
      for each norm_word in group.normal_words:
        if lowercase(norm_word) is in title_lower:
          any_normal_present = True
          break
      if not any_normal_present:
        continue // Try next group

    // 2c. Match Found
    //      - If we reach here, the title satisfies all conditions for this group.
    return True

  // 3. No Match
  //    - If no group's conditions are met.
  return False
```

### Complexity Analysis

- **Time Complexity**: `O(G * (R + N))`, where `G` is the number of word groups, `R` is the average number of required words per group, and `N` is the average number of normal words.
- **Space Complexity**: `O(1)`, as the matching is done in-place.

## 3. New Title Detection Algorithm

The `detect_latest_new_titles` function identifies news items that have appeared for the first time in the most recent data fetch.

### Pseudocode

```
function detect_latest_new_titles():
  // 1. Load Data
  //    - Get a sorted list of all data files for the current day.
  all_files = get_sorted_daily_files()

  if number of all_files < 2:
    return empty_map // Not enough data to compare

  // 2. Parse Files
  //    - The last file is the "latest", all others are "historical".
  latest_titles = parse_titles(last_file_in(all_files))
  historical_titles = new map of sets

  for each file in all_files (except the last):
    titles_in_file = parse_titles(file)
    for each source, title_data in titles_in_file:
      add all title strings to historical_titles[source]

  // 3. Compare and Identify New Titles
  new_titles = new map
  for each source, titles in latest_titles:
    historical_set = historical_titles[source]
    for each title in titles:
      if title is not in historical_set:
        add title to new_titles[source]

  return new_titles
```

### Complexity Analysis

- **Time Complexity**: `O(F * T)`, where `F` is the number of files and `T` is the average number of titles per file. The algorithm must parse all titles from all files.
- **Space Complexity**: `O(H)`, where `H` is the total number of unique historical titles. This is required to store the set of titles for efficient lookup.

---

---
