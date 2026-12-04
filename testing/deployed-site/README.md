# Measurements on the deployed site (https://passdex.site)

Release v1.0.2 (20 Nov 2026), v1.0.3 (21 Nov 2026) and v1.0.4 (22 Nov 2026) on one AWS EC2 t3.xlarge (4 vCPUs, 16 GB). All runs came from one
client in Vietnam over the internet, so the times include the network.

| File | Measurement |
|---|---|
| `latency-sequential-2026-11-20.json` | 30 requests per endpoint, 320 ms apart: p50, p90, p95 per endpoint |
| `photo-to-draft-sequential-2026-11-20.csv` | 12 of the team's photos (two per grade folder and two stacks), one photo per draft, drafts in sequence at least 12 s apart, on v1.0.2. Milliseconds from the start of the upload to a filled draft, and the grade, series name and volume count the draft proposed. Median 16.7 s (10.9–22.2 s); grade on 12, series name on 11, volume count on none |
| `photo-to-draft-sequential-v103-2026-11-21.csv` | The six multi-volume photos of the same set, timed again on v1.0.3, which waits up to 15 s for the volume count. Volume count on 5 of 6; median 16.6 s (17.5 s for the same six photos in the first run) |
| `load-browse-2026-11-20.json` | Closed-loop read-only browsing (search → filter → listing page, 1 s pause) at 10, 50, 100 and 200 virtual users, 60 s each: 37,674 requests, no errors |
| `photo-to-draft-concurrent-2026-11-21.csv` | 3, then 5 photos sent at the same moment from different accounts. Seconds from the start of the upload to a filled draft, and which fields were filled. The backend ran one photo analysis at a time |
| `photo-to-draft-concurrent-2026-11-22.csv` | The same eight photos and rounds, with 1, 2 and 3 photo analyses allowed at a time (`analyses_at_once`; level 1 on v1.0.3, levels 2 and 3 on v1.0.4, which run the same photo-analysis code; v1.0.4 adds the setting and raises the model memory limit from 4 to 6 GB). Gemini used one paid key only. Last of five drafts ready after 57.8, 36.5 and 28.2 s; no errors; the same grades and series names at every level |
| `search-by-photo-2026-11-21.csv` | Search by photo on three photos of Conan books: who read the title (local gallery or Gemini), time, catalog match, active listings returned |

The photos are the team's own. Account names, upload URLs, analysis identifiers and full responses are left out.

Dates in file names follow the paper (Vietnam time, UTC+7); timestamps inside the files are UTC. For example, the
load test in `load-browse-2026-11-20.json` started at 17:31 UTC on 20 Nov, which is 00:31 on 21 Nov in Vietnam, the
date the paper gives.
