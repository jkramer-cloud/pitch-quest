# Pitch Quest v1.0 — student pilot

A browser-based vocal pitch and ear-training studio for PlayForge. All eight practice modes from the teacher preview are retained. No sign-in, no voice recordings, no audio upload. Optional local practice history is paused by default on new profiles. Not a validated music assessment; use for formative practice only.

## Install

Create the separate public GitHub repository `pitch-quest`. Upload `index.html` and `README.md` to its root on `main`. Enable GitHub Pages from `main` / root. Open https://jkramer-cloud.github.io/pitch-quest/ directly in Chrome. Then install the separate PlayForge catalog package. No additional dependencies or API keys.

## Chromebook pilot

1. Use a quiet room and headphones if available. Click **Test my microphone**, allow browser access, and hum a comfortable note. Check the signal meter and detected note.
2. Try **Match a note**: listen to the target, wait for playback to end, and sing gently. Try raising/lowering pitch.
3. If microphone access is blocked, check site permission and Chromebook input settings with the teacher. Managed policies may require district IT. Do not circumvent policy. Listening activities remain available without microphone access.
4. Stop microphone or leave the tab when finished. Use My Progress only if local history is desired. No names or other personal information in exercise titles or shared links. Practice results are not secure grades.

Changes from v0.8: student-pilot text, direct microphone test and signal meter in Find My Pitch only, fallback to standard browser audio constraints on unsupported-constraint errors (never retries permission denial). Existing activity scoring and modes retained. Actual physical Chromebook microphone and district policy verification are outstanding.

## Previous development notes

# Pitch Quest v0.8 — unpublished teacher preview

This is a cumulative standalone preview for teacher evaluation before PlayForge publication. Begin with TEACHER-QUICK-START.txt. No public hosting, catalog update or release artwork is included.

# Pitch Quest v0.7 — Challenges and Progression

Cumulative standalone PlayForge music practice app. All eight modes are available: My Progress, Teacher Practice Studio, Melody Matching plus Match a Note, Find My Pitch, Singing Coach, Train My Ear, and Vocal Warm-Ups. Batch 4 expands Train My Ear into five exercises.

## Run

Extract the ZIP and open `index.html` in Chrome or Edge. Microphone permissions on local files vary; HTTPS GitHub Pages is recommended for classroom deployment. No dependencies, installation, accounts or external audio service. The existing Back to PlayForge link is retained. This package does not publish or modify the PlayForge catalog.

## Vocal Warm-Ups

1. Enable the microphone. Gently hum or sing a comfortable low note. After approximately 700 ms of a steady detected note, select Save low while the note remains steady.
2. Repeat with a comfortable high note. Both endpoints must be in ascending order (the same note is allowed). They are user-selected practice boundaries, not a measured maximum vocal range or voice classification. The app rounds detected pitches to the nearest chromatic note. Saved endpoints remain in memory for the session only.
3. The personal range becomes active automatically. Alternatively, use any existing Practice range preset. Select a single note, three-note arch (1–2–3–2–1), five-note arch (1–2–3–4–5–4–3–2–1), ascending or descending major scale. The root selector contains only pitches for which the whole pattern fits the chosen range. If the range is too narrow, select a shorter pattern rather than stretching your voice.
4. Choose a gentle hum or Oo, Ah, or Ee. The app provides pitch feedback, not pronunciation or vocal technique assessment. Hear pattern plays the entire sequence. Start exercise plays one reference tone at a time, waits briefly for playback to end, and then opens a four-second singing window. Match the target continuously for the selected difficulty's hold requirement. Rest and choose Next note when ready. If a note is not matched, retry or skip it. Stop at any time. Each matched note contributes once to session progress; the exercise review shows matched notes out of total notes.

## Preserved settings and features

Beginner ±40 cents / 1 second; Intermediate ±25 cents / 1.5 seconds; Advanced ±15 cents / 2 seconds. Existing singing coach modes include Guided, Assisted, Independent and Memory, pitch history, musical staff, five-second attempts and review metrics. The reference keyboard remains available in the original singing modes. The four listening-only exercises do not use the microphone. Vocal pitch memory uses the microphone locally.

## Privacy and limitations

All microphone audio is analyzed and discarded locally. No audio is recorded or uploaded. No student names or accounts. Session scores and range endpoints are not persisted. Batch 7 adds a separate optional persistent journal of completed practice activities; see below. Practice one singer at a time in a quiet room, preferably with headphones. Stop if anything feels uncomfortable. These measurements are practice feedback, not a grade, medical assessment, or vocal diagnosis. Pitch detection may misidentify noisy or overtone-heavy signals. Earlier exercises do not evaluate rhythm. Melody Matching provides approximate note-window timing coverage, not a precise rhythm or onset assessment. No exercise evaluates articulation or vocal technique.

## Batch 4 — Ear Training Studio

- Higher/lower: original chromatic pitch direction exercise with three difficulty settings.
- Fine differences: compare two tones separated by less than a semitone. Nonzero offsets are 40/60/80 cents at beginner, 20/30/40 at intermediate, and 10/15/20 at advanced. Identical tones are included at every level.
- Intervals: identify the distance between two successive tones. Beginner uses ascending unison, major second, major third, perfect fifth and octave; intermediate adds minor third and perfect fourth, and may descend; advanced includes all semitone distances from unison to octave. Answer choices are shuffled. An expandable interval reference provides audible ascending examples.
- Sharp/flat: compare an in-tune reference against a second tone offset by 35/45 cents at beginner, 20/30 at intermediate, and 10/15 at advanced, or identical. Pitch standards are equal temperament with A4 = 440 Hz.
- Vocal pitch memory: hear a reference, wait 2, 4 or 6 seconds, then sing or hum for five seconds. No pitch name or live voice feedback is displayed during the attempt. Review target, final stable note, mean absolute error, longest matching hold and reliable vocal coverage. Choose a new target or retry the same reference. Uses preset or session comfortable range captured in Vocal Warm-Ups. Match requirements follow existing difficulty settings. Each completed memory attempt counts toward its own exercise score; a successful match also counts toward notes matched. Listening accuracy excludes memory attempts.

Every listening question is generated within the selected range and has a single correct answer. Immediately repeated tone pairs are avoided where possible. Answers unlock only after playback, and each question is scored once. Switching exercises or changing settings cancels playback or an active memory attempt. Session scores are local and temporary; reset clears all scores. There are no student accounts, recordings or uploads. Use headphones and a quiet room; this is a practice aid, not a grade or a formal assessment of musical ability.

## Batch 4 verification (historical)

JavaScript syntax checked. Isolated headless Chromium tests with mocked Web Audio and microphone signals passed 12,000 generated-question bounds/answer checks; all four listening modes' playback gates and scoring; memory matching and concealed feedback; cancellation; audio failure recovery; microphone stop when switching to listening-only exercises; mobile width at 390 px; score reset; and the four original vocal practice workflows (matching, pitch exploration, singing coach, single-note warm-up). An additional end-to-end silent-memory regression run did not complete within the test timeout; silence behavior is not claimed as verified in this batch. Actual audio playback through hardware, live voices, physical Chromebook microphones, classroom acoustics and district permissions remain untested. No deployment or PlayForge catalog update has been made.

## Batch 5 — Melody Matching

- Choose three, five, or seven/eight-note original major-scale phrases. Each generated phrase fits entirely within the selected preset or session-only personal range. A narrow range may require a shorter phrase.
- Choose 60, 75 or 90 BPM, even quarter notes or mixed quarter and half notes. Staff, current note highlight, beat count, and optional movable-Do solfège or note-name labels guide practice. The staff uses explicit accidentals, not full engraved sheet music.
- Hear melody previews the whole phrase without a microphone. Listen & sing plays the reference, provides a short breathing pause and a silent two-beat count-in, then opens a timed singing phase. Reference tones do not play during singing. Results-only feedback hides live vocal information but retains the score and timing guide.
- Each note is marked matched if at least 60% of its scheduled duration contains detected pitch within the selected difficulty tolerance (40/25/15 cents). Correct-time and voiced-time percentages use the entire scheduled note window as denominator, so silence and unvoiced portions do not count as correct. Mean absolute error is calculated only over detected voiced samples. Timing is an approximate coverage measure, not calibrated attack/offset detection; microphone buffer and browser scheduling latency can affect transitions. The 60% threshold is provisional and is not a grading recommendation.
- Retry repeats the same melody; New melody generates another. Stop, switching modes, or hiding the page cancels the active phrase. No recordings, accounts or uploads.

## Batch 5 verification

22,440 generated phrase checks covered ranges, lengths, scale degrees and rhythm choices. Headless Chromium with simulated microphone input passed a correct mixed-duration three-note phrase (3/3, 95% correct time in the observed run), a silent attempt (0/3, 0% voiced and correct time), results-only feedback, preview cancellation, mode switching and 390px mobile width checks. All previous modes remain in the cumulative file; navigation regression checked. Physical singing, real microphone and sound hardware, browser timing calibration and school permissions remain unverified. No public deployment or PlayForge catalog update.


## Batch 6 — Teacher Practice Studio

1. Open Teacher studio. Name an activity, then choose Custom singing phrase or Interval listening quiz.
2. For singing, click piano keys to add 1–12 chromatic notes between A2 and E5; select 1, 2 or 4 beats before adding each note. Click any note chip to remove it. Undo removes the last note. Preview the phrase. Set tempo (60/75/90/105/120 BPM), tolerance (15/25/40 cents), matched time threshold (50/60/75% of each note), and live or post-attempt feedback. Single notes support sustained pitch exercises; repeated notes and patterns support warm-ups and interval singing. Fixed teacher phrases use letter names, not assumed solfège; no automatic transposition. Check that all notes are comfortable before singing. Whole-note rendering is approximate, not formal engraving.
3. For interval listening, choose two or more interval distances from unison through octave, a listening range, direction and 5/10/15 questions. Each randomized question stays within range, answer order is shuffled, and the correct answer is revealed after answering. Select Finish quiz after the final answer to record a completed attempt. No microphone needed.
4. Try exercise launches the activity. Assigned singing settings remain fixed until returning to the studio or another mode. Save to library stores up to 50 exercises in the current browser (if browser storage is available). Load and Delete selected manage the local library. Download exercise JSON creates a portable backup; import accepts validated version-1 JSON up to 16 KB. No executable code is imported.
5. Create share link encodes the exercise settings in the page URL fragment. Once hosted on HTTPS, copy the link into Google Classroom or another school-approved channel. The link opens the activity directly on a new visit, without auto-playing audio or asking for microphone access. Links generated from local file URLs are not portable across computers. No hosting or Classroom integration is performed by this package. Settings are visible and editable by students, not secured assignments. Do not put student names or sensitive information into exercise titles.
6. Download practice summary exports a text file containing current-session pitch and listening totals, melody counts, completed custom exercise results and per-note or per-question detail. It does not include recorded audio or student names. The student must manually submit it if the teacher requests it. The global session reset clears results, not saved exercise templates. Reports are temporary, self-reported practice evidence and not tamper-resistant grades.

## Batch 6 verification

Headless Chromium with simulated microphone audio: a custom chromatic three-note phrase at 120 BPM scored 3/3 with 93% on-pitch time in the observed run. A five-question teacher interval quiz scored 5/5, and 3,000 generated-question checks covered interval distances, allowed ranges and directions. Verified local library save/load with mocked browser storage, exercise URL serialization and parsing, assigned setting preservation, summary download, mode navigation and 390 px mobile width. Direct browser navigation to a test HTTPS origin was blocked by the test environment; real hosted link opening, persistent browser storage, district Chromebook permissions and actual singing remain to be verified. No PlayForge publication or repository changes.


## Batch 7 — My Progress

Open My Progress to see a rotating daily challenge, practice days, current and best streaks, completed daily challenges, skill-specific progress, milestones and suggested next practice. All seven earlier modes remain available. Daily challenges cycle through nine skills using the browser's local calendar date, with no network calls or missed-day penalties. Any difficulty counts. Three successful individual note holds or three listening answers (correct or incorrect) complete the corresponding challenge; warm-ups require a finished pattern with at least one matched note, coach and memory require a completed attempt with at least 500 ms of reliable voice, and melody matching requires a completed phrase with at least 15% detected voiced time. Silent coach/memory/melody attempts are recorded for review but do not count toward practice days or challenges. A warm-up with no notes matched is likewise not streak-eligible. Teacher quizzes count when Finish quiz is selected. Find My Pitch is unscored and not recorded. Cancelled activities do not create journal entries.

The progress graph shows up to 14 recorded days for the selected skill and difficulty. Match a Note tracks successful holds only, not attempted-note accuracy. Coach and memory show successful holds as a percentage of completed attempts and best mean absolute pitch error over attempts with reliable voice. Warm-ups and melodies show matched notes; listening activities show correct answers; teacher settings are grouped separately as custom and may vary. Listening daily personal best requires at least five answers on a day. Settings including range, tempo, visual help and exercise length can differ even within one difficulty, so comparisons are approximate. Suggested practice is based on exposure, not a formal mastery or placement test. No leaderboard or punitive streak system.

History is enabled by default and stored separately from session totals and teacher templates under `pitch-quest.progress.v1`. Only randomly generated record keys, local dates, skill, difficulty, numeric results and eligibility flags are kept; no names, raw audio, exercise titles or teacher/student account information. Storage is browser-local and is not encrypted, synced, or tamper-resistant. On shared Chromebooks, pause history or clear it before another student uses the same browser profile. Pausing retains existing history but prevents new entries. Clear practice history prompts for confirmation and does not affect teacher templates or current-session scores. Reset session scores does not erase the journal. If browser storage fails, the app reports that history may only be available in the current session. The journal retains up to the most recent 5,000 records, so older milestones and streak statistics may eventually age out. Export a version-1 JSON backup and import it on another browser to merge validated records without double-counting identical record IDs. Invalid, conflicting, oversized and future-date records are rejected; keep backups in a school-approved location. No automatic sync or central reporting. Results are formative feedback only.

## Batch 7 verification

Headless Chromium tests at 390 px verified dashboard rendering, rotating daily challenge completion, streak calculations across month boundaries, skill-specific chart/record calculations, pause/resume, JSON download, duplicate import, invalid import rejection, mocked storage reload, confirmed history clearing, session reset isolation, one actual listening question workflow and one simulated microphone pitch match recording, navigation across all eight modes and no JavaScript page errors in the tested flows. Regression on v0.7 also passed a simulated teacher melody (3/3), a five-question teacher quiz (5/5), 3,000 interval generator checks, teacher exercise save/load, report downloads and link serialization. Physical microphone, Chromebook policies, actual hosted sharing, real browser persistence and classroom usability remain to be verified. No publication or catalog changes were made.


## Batch 8 — Teacher preview

New: a quick-start and troubleshooting panel, non-prompting capability check, global microphone status/stop, error-specific guidance, cancellation of stale permission requests, automatic microphone release when hidden, keyboard arrow/Home/End mode navigation, visible focus and a skip link. New browser profiles start with progress history paused; prior stored preferences are respected. Existing local teacher libraries and practice features are retained.

Verification: JavaScript syntax and isolated Chromium browser checks passed for all eight mode navigation, 390px width, keyboard navigation, simulated Web Audio pitch match, default paused history and opt-in, microphone stop, simulated permission denial, stale permission response after mode switch, hidden-page stream release, listening playback/scoring, and no JavaScript page errors in tested flows. Direct file navigation was blocked by the test environment administrator; real microphone, local-file behavior, school browser policy, persistent storage and hosted sharing are not verified. No full accessibility audit or real singer testing performed.
