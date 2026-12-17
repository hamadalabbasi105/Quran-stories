# Daily Story runbook (@al.quran.kareem105)

The 7 AM scheduled task follows this file. Change the rules here, not in the task.

## Files
- `render.py`: makes the slides. `python3 render.py content.json OUT_DIR` writes `1.jpg 2.jpg 3.jpg` (+ `friday.jpg` on Fridays). Exit code 2 = do not post.
- `fonts/`: Amiri Quran (verses), Tajawal (everything else). Both under the SIL Open Font License.
- `YYYY-MM-DD/`: that day's `content.json` and slides.
- `posted.json`: Instagram media ids per date. Use it to avoid double-posting.

## A. Morning content run (6:57, with the email). Makes the slides; does NOT post.
1. If today's folder already exists with its slides, skip to the email.
2. Write `YYYY-MM-DD/content.json` from the same content as the morning email:
   - `ayahs`: `{"surah": N, "name": "<Arabic surah name>", "from": A, "to": B}`. The verse text is downloaded by render.py from the King Fahd Complex Hafs edition. Never type verse text into content.json.
   - `hook`: a short curiosity question (no emoji).
   - `meaning` + `meaning_src`, `story` + `story_src`, `lesson`: same wording as the email. Quran quoted inside the story goes in «» quotes.
   - `date_label`: e.g. "الثلاثاء ٢٤ نوفمبر".
   - Fridays only: `friday` = `{"title": "جمعة مباركة", "items": [[text, source], ...], "closing": "..."}`. 2–3 Friday sunnahs or a Friday dua, each with an authentic source (e.g. Kahf: al-Hakim/al-Bayhaqi, graded sahih by al-Albani; salawat: Abu Dawud 1047; hour of response: al-Bukhari 935, Muslim 852). Rotate the wording week to week.
3. Run render.py. If it prints `text too long`, shorten the story/meaning faithfully (keep the meaning, same sources) and retry, at most twice. Any other RENDER ERROR: do not post; report it.
4. Look at the three slides (Read the images) and check nothing overlaps or is cut off.
5. Commit the day's folder and push to `main`. Get the commit SHA with `git rev-parse HEAD`.

## B. Story posting run (separate task, about 7:35). Posts quietly; no email unless something is wrong.
Goal: post like a person would, so Instagram's automation checks are not triggered.
1. Find today's folder `YYYY-MM-DD/` and the commit that added it (`git log -1 --format=%H -- YYYY-MM-DD`). If it doesn't exist, stop silently (the morning run already reported its own problem).
2. If `posted.json` already has today's date, stop. Never post the same day twice. Missed days are never posted later.
3. HEALTH CHECK: Windsor `get_data`, connector `instagram`, account `17841455318700489`, fields `followers_count`, `media_count`, date_preset `last_1dT`, force_refresh true. If it errors: post nothing, add today to `blocked.json` with a short reason, commit, push, and send the warning email (step 7).
4. WAIT before the first post, picked with python `random`, using `sleep` in chunks of at most 9 minutes:
   - Normal day: a random 5–50 minutes (first post lands roughly 7:40–8:25 Bahrain time, different every day).
   - Cool-down: if `blocked.json` has a date within the last 3 days, a random 30–60 minutes instead.
5. POST with Windsor `execute_action`, connector `instagram`, action `create_story`, account `17841455318700489`, in order 1 → 2 → 3 (Fridays: then `friday.jpg`), image_url `https://raw.githubusercontent.com/hamadalabbasi105/Quran-stories/<that commit SHA>/YYYY-MM-DD/<n>.jpg`.
   - Between slides wait a random 2–6 minutes (cool-down: 4–8 minutes). Never two posts in the same minute.
   - If a post fails, wait 3 minutes and retry that slide once. If it fails again, stop (no later slides), treat it as blocked (step 3) and send the warning email.
6. Record each media id in `posted.json`; commit and push at the end. Success: no email, no message.
7. WARNING EMAIL (only when blocked or failed): Gmail send_message to hamad.alabbasi105@gmail.com, subject "⚠️ الستوري متوقفة اليوم", short Arabic RTL body: the exact error, then the fix: (1) سجّل الدخول من موقع www.instagram.com في المتصفح (وليس من التطبيق) بحساب al.quran.kareem105 وأكمل كل الطلبات، (2) أعد الربط من الرابط واختر الحساب واضغط الزر الأخضر. Get the reconnect link at run time from Windsor `get_connector_connect_info` (connector `instagram`). Never write that link into this repository. Address him as Captain.

## Never
- Never change account settings, follow, comment, DM or delete anything, and never start ads. Account-growth ideas go in the email as suggestions only; Hamad decides.
- Never depict prophets, angels or God. Never use unverified stories or disputed rulings.
