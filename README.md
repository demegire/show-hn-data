# Show HN data

Raw data behind [How to get your Show HN to the front page](https://demegire.com/blog/show-hn-front-page).

A script polled Hacker News about once a minute and recorded every Show HN it could see: points, comments, rank on /news and rank on /show. Everything here comes from public HN pages and APIs.

## `show-hn-2026-11-22/`

The main dataset: Show HNs posted from Aug 30 to Nov 22, 2026.

| File | What it is |
|---|---|
| `hn_story.parquet` | One row per story the script saw (11,300). `story_id`, `title`, `url`, `author`, `posted_at`, `original_posted_at`, `first_sampled_at`, `last_sampled_at`. |
| `hn_vote_sample.parquet` | One row per observation (921,415). `story_id`, `sampled_at`, `points`, `comments`, `top_rank` (rank on /news, 1–500, empty when not ranked), `show_rank` (rank on /show, 1–200), `dead`. |
| `hn_api.json` | A pull from the HN Algolia and Firebase APIs on Nov 22 for every Show HN since Aug 30 (11,986 stories), including ones the script missed. `fb_score` and `fb_comments` are the final counts from Firebase. `users` has karma, account creation time and number of submissions for 9,257 authors. |
| `db_meta.txt` | Export time. |

Things to know:

- Sampling started on Sep 2 at 16:00 UTC. Posts from before that only have a partial history.
- The script was down from Sep 20 14:26 to Sep 27 11:45 UTC, and briefly on Nov 18 from 10:59 to 13:06 UTC.
- A handful of posts were first seen hours after they were posted, or stopped being followed before they took off. For those, the samples miss part of their history; compare `fb_score` with the last sampled `points`.
- Times are UTC.

## `all-stories-2026-12-04/`

From Nov 23 the script recorded every new HN story, not only Show HNs, and the author's karma at the moment the story first appeared. The post uses this for the karma chart.

| File | What it is |
|---|---|
| `story.parquet` | 17,905 stories. Adds `type`, `author_karma`, `author_created_at`, `has_text` and `text_len`. |
| `sample.parquet` | 1,296,560 observations. Adds `ask_rank` (rank on /ask). |
| `meta.txt` | When the all-stories switch happened. |
