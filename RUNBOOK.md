# Daily Story runbook (@al.quran.kareem105)

The 7 AM scheduled task follows this file. Change the rules here, not in the task.

## Files
- `render.py`: makes the slides. `python3 render.py content.json OUT_DIR` writes `1.jpg 2.jpg 3.jpg` (+ `friday.jpg` on Fridays). Exit code 2 = do not post.
- `fonts/`: Amiri Quran (verses), Tajawal (everything else). Both under the SIL Open Font License.
- `YYYY-MM-DD/`: that day's `content.json` and slides.
- `posted.json`: Instagram media ids per date. Use it to avoid double-posting.

## Daily steps (Bahrain date)
1. If `posted.json` already has today's date with all slides, stop. Never post the same day twice.
2. Write `YYYY-MM-DD/content.json` from the same content as the morning email:
   - `ayahs`: `{"surah": N, "name": "<Arabic surah name>", "from": A, "to": B}`. The verse text is downloaded by render.py from the King Fahd Complex Hafs edition. Never type verse text into content.json.
   - `hook`: a short curiosity question (no emoji).
   - `meaning` + `meaning_src`, `story` + `story_src`, `lesson`: same wording as the email. Quran quoted inside the story goes in «» quotes.
   - `date_label`: e.g. "الثلاثاء ٢٤ نوفمبر".
   - Fridays only: `friday` = `{"title": "جمعة مباركة", "items": [[text, source], ...], "closing": "..."}`. 2–3 Friday sunnahs or a Friday dua, each with an authentic source (e.g. Kahf: al-Hakim/al-Bayhaqi, graded sahih by al-Albani; salawat: Abu Dawud 1047; hour of response: al-Bukhari 935, Muslim 852). Rotate the wording week to week.
3. Run render.py. If it prints `text too long`, shorten the story/meaning faithfully (keep the meaning, same sources) and retry, at most twice. Any other RENDER ERROR: do not post; report it.
4. Look at the three slides (Read the images) and check nothing overlaps or is cut off.
5. Commit the day's folder and push to `main`. Get the commit SHA with `git rev-parse HEAD`.
6. HEALTH CHECK before any post: Windsor `get_data`, connector `instagram`, account `17841455318700489`, fields `followers_count`, `media_count`, date_preset `last_1dT`, force_refresh true.
   - If it errors (checkpoint, "log in to www.instagram.com", "sign in again", no account configured): post NOTHING today. Add today's date to `blocked.json` with a short reason, commit and push. Go straight to the email (step 9, blocked version).
7. HUMAN-LIKE TIMING (Instagram flags bursts of posts from servers):
   - Normal day: wait until a random time between 06:50 and 07:20 Bahrain time before the first post (use `sleep` in chunks of at most 9 minutes; pick the time with python `random`).
   - Cool-down day: if `blocked.json` has a date within the last 3 days, wait until a random time between 07:10 and 07:30 instead, and use the longer gaps below.
   - Between slides wait a random 60–180 seconds (cool-down day: 180–300 seconds).
8. Post with Windsor `execute_action`, connector `instagram`, action `create_story`, account `17841455318700489`, in order 1 → 2 → 3 (Fridays: then `friday.jpg`), with
   `image_url = https://raw.githubusercontent.com/hamadalabbasi105/Quran-stories/<SHA>/YYYY-MM-DD/<n>.jpg`.
   If a post fails, wait 2 minutes and retry that slide once. If it still fails, stop (no later slides) and treat it like a blocked day. Never retry in a loop.
   Record each media id in `posted.json`; commit and push at the end.
9. EMAIL (send after posting):
   - Posted: end with "📱 الستوري: نُشرت (<n> شرائح) الساعة <time>".
   - Blocked: put a box at the TOP of the email, before the verse: "⚠️ الستوري متوقفة اليوم", the exact error, and the fix:
     (1) سجّل الدخول من موقع www.instagram.com في المتصفح (وليس من التطبيق) بحساب al.quran.kareem105 وأكمل كل الطلبات،
     (2) ثم أعد الربط من الرابط المرفق واختر الحساب واضغط الزر الأخضر.
     Get the reconnect link at run time from Windsor `get_connector_connect_info` (connector `instagram`). Never write that link into this repository.
   - Fridays: include the friday.jpg link.
10. Missed days are never posted later. Each day posts only its own set.

## Never
- Never change account settings, follow, comment, DM or delete anything, and never start ads. Account-growth ideas go in the email as suggestions only; Hamad decides.
- Never depict prophets, angels or God. Never use unverified stories or disputed rulings.
