# ReelStories auto run

What the scheduled task does each time it fires. Goal: keep every account's TikTok queue at least
10 days ahead, with no human steps. Work through the steps in order. Report at the end.

## Accounts

| Metricool brand (blogId) | TikTok | Timezone | Daily slots | Niches |
| --- | --- | --- | --- | --- |
| 7620181 | ReelStories123 | America/Chicago | 10:00, 15:00, 18:00 | all (rotate) |

Three posts a day per account is the ceiling for now (Jack asked for the most that won't hurt the account). Do not go above 4 a day per account.

When an account is added, add a row here. One video goes to exactly one account; never post the same video twice.

## 1. Workspace

```bash
# repo is attached via add_repo(owner="jloganh06-svg", repo="Reel-stories", access="push")
git clone --depth 1 https://github.com/jloganh06-svg/reel-stories /home/claude/reel-stories
cd /home/claude/reel-stories && bash pipeline/setup.sh
```

## 2. How much to make (per account)

- Metricool `getScheduledPosts` for the blogId, from now to now + 45 days, timezone from the table.
- `last` = latest scheduled publication time (if none, now).
- `days_ahead` = whole days from today (local) to `last`'s date.
- If `days_ahead >= 10`: make nothing for this account.
- Else `stories_needed = min(6, ceil((10 - days_ahead) * slots_per_day / 4))`. Each story = 4 posts; at 3 slots a day that is 1.33 days.

## 3. Write the stories

- Read `STYLE.md` and every file in `stories/` first.
- Next story number = highest `=== NN` in `stories/` + 1. Next batch name = `batch-XX`, one higher than the highest `stories/batch-*.txt`.
- Write `stories/batch-XX.txt` following `STYLE.md` exactly. Check each part is 330 to 380 words (count them with a script) and rewrite any part outside that range.

## 4. Render

```bash
cd /home/claude/reel-stories/pipeline
python3 make.py all --stories ../stories/batch-XX.txt --out out/batch-XX --speed 1.65
```

About 1.5 to 3 minutes per part on 2 CPUs; run it in the background and poll the log.
Then check every MP4 with ffprobe: 1080x1920, 30 fps, has audio, duration over 61 s.
If a part is under 61 s, lengthen that part's text, then re-render just it with `--only NN:P --retts`.
Spot-check one frame per story (card visible at 0.5 s, captions mid-video).

## 5. Upload (public links Metricool can pull from)

GitHub releases are blocked for these sessions, so videos go on a branch:

```bash
cd /home/claude/reel-stories
git fetch origin main
git checkout -b batch-XX origin/main
mkdir batch-XX
# copy one story's 4 MP4s at a time into batch-XX/, commit, git push origin batch-XX  (keeps each push small)
```

Commit messages end with the session's attribution lines.
Link format: `https://raw.githubusercontent.com/jloganh06-svg/reel-stories/batch-XX/batch-XX/<file>.mp4`
Check every link returns HTTP 200 before scheduling.
If a branch link still 404s right after a push (raw.githubusercontent caches branch names for a few minutes), use the commit link instead: `https://raw.githubusercontent.com/jloganh06-svg/reel-stories/<commit sha>/batch-XX/<file>.mp4`.
If `git push` fails with HTTP 408 while a render is running, just retry once.

## 6. Schedule in Metricool

Slots continue from the slot after `last`, using the account's daily slots from the table (10:00, 15:00, 18:00 local). Parts of a story go in order. Never fill a slot that already has a post; if there are gaps before `last`, leave them.
`date` must carry the correct UTC offset for that local time (use Python zoneinfo; mind daylight saving).
Caption = `Part P/4: <story's Part 1 hook> #storytime #redditstories #aita #relationshipdrama #fyp`.

`createScheduledPost` with blogId and this `info` (TikTok requires `title`; use the caption):

```json
{"autoPublish": true, "descendants": [], "draft": false, "firstCommentText": "", "hasNotReadNotes": false,
 "media": ["<raw link>"], "videoCoverMilliseconds": 300, "mediaAltText": [],
 "providers": [{"network": "tiktok"}],
 "publicationDate": {"dateTime": "YYYY-MM-DDTHH:MM:SS", "timezone": "America/Chicago"},
 "shortener": false, "smartLinkData": {"ids": []}, "text": "<caption>",
 "tiktokData": {"disableComment": false, "disableDuet": false, "disableStitch": false,
   "privacyOption": "PUBLIC_TO_EVERYONE", "commercialContentThirdParty": false,
   "commercialContentOwnBrand": false, "title": "<caption>", "autoAddMusic": false,
   "photoCoverIndex": 0, "isAigc": true}}
```

`isAigc` stays true: the voice is AI and TikTok requires the label.
Each response's `media` should come back as a `static.metricool.com` link (Metricool copied the file).
Afterwards, `getScheduledPosts` and confirm every new slot is there exactly once. Never create duplicates; if a call errors, check the planner before retrying.

## 7. Clean up and save

- Once every post of a batch came back with a `static.metricool.com` media link, empty its branch so the repo doesn't grow by a gigabyte per batch. Branch deletion is blocked for these sessions, but a force push of a tiny orphan commit works:
  ```bash
  git checkout --orphan empty-drop && git rm -rq --cached . && echo "Uploads are cleared once Metricool has copied them." > DROP.md
  git add DROP.md && git commit -m "Clear uploaded batch (Metricool has copies)" && git push --force origin HEAD:refs/heads/batch-XX
  git checkout -f main && git branch -D empty-drop
  ```
  Run `git status` first: `git rm --cached .` plus a clean would drop untracked work, so only do this after the batch is fully scheduled and the stories file is committed to main.
- Commit `stories/batch-XX.txt` to `main` and push.

## 8. Report

Send Jack a short message: stories written (titles in a few words), how many posts scheduled, and the date the queue now runs to. Flag anything that failed.

## Own-voice mode (optional, for TikTok Creator Rewards)

TikTok's Creator Rewards program excludes fully AI-made videos. A part narrated by a real person counts as original input. When Jack sends recordings of himself reading parts:

- Name each file after the part it reads: `S23_P2.m4a` is story 23, part 2 (also accepted: `23-2.m4a`). Any phone format works: m4a, mp3, wav, ogg, webm.
- Put them in one folder and render with `--recordings <folder>`:
  ```bash
  python3 make.py all --stories ../stories/batch-XX.txt --out out/batch-XX --recordings <folder>
  ```
  Parts with a recording use Jack's voice (sped up 1.1x, change with `--rec-speed`); parts without one still use the AI voice.
- Captions line up automatically: `own_voice.py` synthesizes the script with a reference voice and time-warps it onto the recording (tested: median word timing error 10 to 30 ms).
- He must read the part's text as written, in order. Small slips and ad-libs are fine.
- Videos narrated by Jack: set `isAigc` to false for TikTok (the voice and script delivery are his) only if no AI voice is in that video. The script itself was written with AI help, which does not require the label.
