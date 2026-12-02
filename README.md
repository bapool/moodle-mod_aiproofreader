# AI Proofreader

An activity module for Moodle 4.5 that gives students AI-generated writing feedback on a draft before they submit a final version, then helps the teacher grade with the full picture: draft, feedback, final, and an AI comparison of whether the feedback was actually followed.

Built for National Trail Local Schools as part of the K-12 AI Infrastructure Program grant, focused on formative writing feedback in ELA, Science, and Social Studies (grades 5-12, though it works for any grade level from 3-12).

## How it works

1. The teacher creates an AI Proofreader activity with assignment instructions, a grade level, and optional additional AI instructions (a private field only the AI sees - useful for a rubric's key points or specific concepts a strong answer should cover).
2. The student submits a draft (typed text, an uploaded Word document, a pasted Google Drive link, or a Google Doc selected directly from their Drive via the file picker).
3. The AI generates feedback split into two parts: **Grammar and Spelling**, and **Assignment Specifics** - calibrated to the student's grade level and target reading level (Lexile).
4. If surveys are turned on (see below), the student completes a short survey, then submits a final version. If surveys are off, the student just submits a final version.
5. The AI compares the draft, the feedback, and the final version, and generates a 1-5 score for the teacher on how well the student incorporated the feedback - weighted so it doesn't penalize students for skipping feedback that was optional depth versus something that was actually required.
6. The teacher reviews everything (draft, feedback, final, AI comparison, and the student's survey answers if surveys are on), completes a short survey of their own if surveys are on, and enters a grade.
7. On the grading page the draft and final are shown with the student's own formatting (bold, italics, indents, alignment, line spacing - e.g. MLA format), whether they were typed, uploaded as Word documents, or submitted from Google Docs, with a link to the original file or Doc underneath. The page also says whether the final version actually differs from the draft - the only change check available for Google Drive and uploaded submissions, whose content can't be compared before the student submits (students choosing those types are told this on the final submission form).
8. If a final version is unacceptable, or was submitted for grading by mistake, the teacher can click "Return to draft" (on the overview table or the grading page) to send it back for revision. The student is notified via Moodle's messaging system (bell icon plus email, per their own notification preferences). When they open the activity, a yellow notice at the top (above Assignment instructions) says their teacher returned the final submission to draft, so they know why it is open again; it disappears once they resubmit. They see their existing AI feedback again and resubmit a final version, with their previous survey answers pre-filled (and editable - changing them updates their existing answers rather than adding a second set). Returning an already-graded submission keeps the grade (and comments) in the gradebook until the teacher regrades the resubmitted version.
9. **Grade now (students who won't do the assignment).** For a student who hasn't made a final submission - at any stage, including "Not yet started" - once the due date has passed (or at any time if the activity has no due date), the teacher can click "Grade now" on the overview table and enter a grade (a zero, or partial credit for a draft) with comments. The Grade now page shows the student's draft and AI feedback if they got that far, plus the previous final version if the submission was returned to draft. There's no teacher survey, since there's no work to judge. The grade goes straight to the gradebook, but the assignment is deliberately **not** closed: the student sees their current grade with a message that they can still complete it, and can carry on through the normal draft, feedback and final steps. The overview shows "Graded before submission" (with an "Update grade" button) meanwhile. The point is to let teachers record a zero without taking away the student's reason to finish.
10. **Submitted after grading.** When a student who already has a grade (from Grade now, or kept after a return to draft) makes their final submission, the overview shows "Submitted after grading" with a highlighted "Regrade" button, the grading page explains that the earlier grade is loaded and stays in the gradebook until a new one is saved, and the teacher who entered the grade gets a Moodle notification. Regrading uses the normal grading page, including the teacher survey.
11. **Finalize grade (end of the grading period only).** For a student who submitted a draft and got AI feedback but never made a final submission, once the due date has passed (or at any time if there is no due date) the overview shows a "Finalize grade" button next to "Grade now". A popup warns the teacher that it is ONLY for closing the assignment at the end of the grading period, and that "Grade now" (which leaves the assignment open) should be used while work can still be collected. On confirmation the student's draft - typed text, uploaded file or Google Doc - becomes their final submission exactly as it is, the submission is marked `teacherfinalized`, the AI comparison runs (told that the teacher, not the student, made the draft final), and the teacher lands on the normal grading page to enter the grade and complete the teacher survey. The student can no longer change the work; their activity page says it is graded and closed, and if surveys are on and they never answered one, offers the student survey on its own so the research data is still complete. A teacher can still "Return to draft", which reopens it and clears the flag.

### Decimal grades
Grades can include decimals (for example 87.5), the same as other Moodle graded activities. Teachers type them using their own language's decimal separator. Grades and maximum points are displayed with the number of decimal places the gradebook uses for this activity: the grade item's "Overall decimal points" setting (Gradebook setup > Edit grade item), which falls back to the course setting and then the site default (Site administration > Grades > Grade item settings, 2 out of the box). So an activity out of 100 shows "87.50 / 100.00" by default, matching Assignment. Maximum points stays a whole number, as in Assignment.

### The teacher's submissions table
The activity page shows teachers a "Student submissions" table modelled on the core Assignment grading table, so it feels familiar: profile picture and name, action buttons, a coloured status badge, the current grade, and when the student last submitted. Click a column heading to sort. The group selector above it is Moodle's standard one, so the group a teacher picked elsewhere in the course (a quiz, the gradebook) is already selected, and stays selected as they move on. Orange buttons and badges mean the teacher needs to grade something; green means graded; grey means the student hasn't started or is still working. Unlike Assignment there is no quick grading - grades are always entered on the grading page so the teacher survey and AI comparison review are part of every grade.

### PII redaction (de-identified copies)
When turned on in site settings, a nightly task (2:30 AM, `\mod_aiproofreader\task\redact_pii`) makes a de-identified copy of each draft and final in `initialtextredacted` / `finaltextredacted`, and of the AI feedback and AI comparison in `feedbackgrammarredacted` / `feedbackassignmentredacted` / `aicomparisonredacted` (the feedback and comparison often quote the student's sentences, so they can carry the same names). The originals are never changed. It works in three steps:
1. **Local places and organizations, known names and Google links, in code.** First, every entry in the **Local places to redact** setting (towns, cities, villages, townships and counties near the school) becomes `[Town]`, and every entry in **Local organizations to redact** (the school and district names, clubs, teams, mascot and other local organizations) becomes `[Organization]`. These lists hold only local proper names, so they are matched as whole words or phrases in any letter case, longest first ("National Trail High School" before "National Trail"). Then every name of everyone enrolled in the course - students, classmates and teachers, any role, active or not - is replaced exactly: first, middle and alternate names with `Fname`, last names with `Lname`. Matching is whole-word; a lowercase match is left alone (so "will" or "hope" in a normal sentence survives) unless it follows a title like "Mr." or "Mrs.". A known name that is part of someone else's full name - "Thomas Jefferson" when a classmate is called Thomas - is left for the AI, which keeps historical figures. Google Docs/Drive links become `[link]`. None of this is sent to the AI; a text with nothing else left (a pasted link) is saved without calling the AI.
2. **The AI** redacts everything else: family, friends and other people not in the course, emails (`[email]`), phone numbers (`[phone]`), street addresses (`[address]`), and any small local town or local organization the lists missed (`[Town]`, `[Organization]`). It is told to keep states, countries, large well-known cities and national organizations. It is also given the **Local places for the AI to judge** list: local places whose names are also people's names, ordinary words or famous places elsewhere (Hamilton, Liberty, Gettysburg). Code never replaces these; the AI replaces one with `[Town]` only when the sentence uses it for the local place, so "my grandma lives in Hamilton" is redacted but "Alexander Hamilton" and "the Gettysburg Address" are kept. **Local organizations for the AI to judge** works the same way for ambiguous team, mascot and publication names (Blazers, The Flame), replaced with `[Organization]` only when the sentence means the local one.
3. **Safety checks.** The code step runs once more on the AI's output, and for texts of 500+ characters, output far shorter or longer than the text sent is rejected and retried the next night.

`--test=ID` (below) runs all of this on one submission and prints each step without saving.

To check the results or start over (run from the Moodle folder, e.g. `/var/www/html`):
```
sudo -u www-data php mod/aiproofreader/cli/reset_redaction.php --test=8
sudo -u www-data php mod/aiproofreader/cli/reset_redaction.php --check
sudo -u www-data php mod/aiproofreader/cli/reset_redaction.php --reset
sudo -u www-data php admin/cli/scheduled_task.php --execute='\mod_aiproofreader\task\redact_pii'
```
`--check` lists any redacted text still containing a known name or a listed local place or organization. `--reset` clears all redacted copies so they're redone (add `--courseid=ID` to limit either to one course). The last command runs the task immediately instead of waiting for tonight; repeat it if there are more submissions than the batch size setting.

## Requirements

- Moodle 4.5 or later
- Moodle's core AI subsystem configured with a working AI provider (the plugin calls `core_ai\aiactions\generate_text`)
- Optional: an OpenAI-compatible chat completions endpoint serving a vision-language model (for example vLLM), if you want images in the assignment instructions sent to the AI - see "Image input" below. This is the only case where the plugin talks to an AI service directly.

## Installation

1. Copy the `aiproofreader` folder into `mod/` in your Moodle codebase.
2. Visit **Site Administration -> Notifications** to complete the install.
3. Optionally review **Site Administration -> Plugins -> Activity modules -> AI Proofreader** to adjust the default AI instructions (the base proofreading philosophy and response format sent to the AI for every instance on the site).
   - Under **Default grade level**, "Student grade level source" defaults to None (new activities start at grade 9). Choose the username or profile-field option if your site can supply each student's grade. This also applies when upgrading from an earlier version.
   - Under **Image input (vision model)**, leave "Send images to the AI" off unless you have an OpenAI-compatible endpoint serving a vision-language model.
4. Install **local_aiproofreaderreport** (a separate, required companion plugin - see its own README) to turn on surveys, customize survey questions, control Google Doc text retention, and see usage/survey reporting. AI Proofreader will not install without it already present, or upgrade past it.

## Settings overview

Each activity instance has its own:
- **Assignment instructions** - shown to students, and used as the primary instructions sent to the AI
- **Additional AI instructions** - never shown to students; use this for rubric basics or specific concepts a strong response should cover
- **Additional files** - optional attachments (e.g. a lab sheet) shown to students alongside the instructions
- **Grade level** - a combined grade + target Lexile dropdown (3-12), used to calibrate the AI's vocabulary and complexity. For a new activity it defaults to the lowest grade among the students enrolled in the course (see "Default grade level" below)
- **Minimum length** - 3 sentences (the default) or 2-10 paragraphs. Typed drafts (and typed final versions) can't be submitted below it; Google Drive and uploaded drafts are accepted, but the student's AI feedback says the draft is too short, and the grading page flags a final version that is too short. A paragraph counts when it has at least two sentences, so MLA heading lines and a title aren't counted, and counting stops at a "Works Cited", "Bibliography" or "References" heading
- **Submission types** - online text, Word file upload, and/or Google Drive (a pasted link, or a Google Doc picked directly from Drive via the file picker - either satisfies this type) (at least one required)
- **Grade type** - Point (a grade out of Maximum points, sent to the gradebook) or None (not graded: the teacher still reviews the final version, adds comments and completes the survey, and students see "Teacher review" instead of a grade)
- Standard availability, grade (points, category, pass grade), and completion settings, including the "View the activity" condition. The "Student must make a final submission to complete this activity" rule appears under Completion conditions, and only in courses with completion tracking turned on

When adding a brand-new activity, teachers can also optionally **import from an existing Assignment** in the same course - a dropdown and "Load" button prefill the name, description, dates, grade (including grade type None), grade category, completion conditions (view, submission, receive a grade, passing grade), Restrict access conditions (shown in the form so they can be changed before saving) and the Assignment's own attached files (copied into Additional files, alongside any the teacher already added) from it. The dropdown defaults to showing only Assignments in the section the new activity is being added to (a checkbox lets a teacher broaden it to the whole course - after changing it, click "Load" once to refresh the list, even with nothing selected yet). Saving then automatically positions the new activity directly after the source Assignment and hides the source Assignment from students (it isn't deleted).

Site-wide, controlled from this plugin's own settings (Site administration -> Plugins -> Activity modules -> AI Proofreader):
- **Default grade level** - where each student's grade level comes from, used to pre-fill a new activity's Grade level: the two-digit graduation year at the start of the username (e.g. `27jsmith`; the school year rolls over on 1 July), a custom user profile field, or none (always grade 9 - this is the default). Grades below 3 are rounded up to 3.
- **Image input (vision model)** - off by default. Moodle 4.5's AI subsystem can only send text. When this is on and an activity's instructions or Additional files contain images (PNG, JPEG, GIF or WebP), the prompt and the images (resized to at most 1568 pixels on the longest side, up to a set number per request) are sent directly to the configured OpenAI-compatible chat completions URL, model name and optional API key. Activities without images, and any image request that fails or times out, go through Moodle's AI subsystem as usual. Direct requests are not recorded in Moodle's AI usage reports, and the endpoint's host must not be on Moodle's cURL blocked hosts list.
- **PII redaction** - off by default. When enabled, a nightly scheduled task creates a de-identified copy of each not-yet-processed draft/final submission, AI feedback and AI comparison, for safer use when releasing student writing publicly (see Known limitations for details). A batch size setting bounds how many submissions of each type it will process per run. Four lists, one entry per line, cover local places and organizations, as the K-12 AI grant's de-identification steps require: **Local places to redact** (`[Town]`) and **Local organizations to redact** (`[Organization]`) are replaced in code wherever they appear; **Local places for the AI to judge** and **Local organizations for the AI to judge** hold names that are also ordinary words, people's names or famous places (Hamilton, Gettysburg, Blazers), which the AI redacts only when the sentence means the local one. See "PII redaction (de-identified copies)" above.
- **Google Drive links -> Google OAuth 2 service** - "None" by default. **Why it exists:** some students (at National Trail, the middle school) have Google accounts that are not allowed to share "Anyone with the link", so the plugin could not read their pasted links and told them the doc wasn't shared even though it was. When a service is chosen, pasted Google Doc links are read through the Google Drive API while signed in as that service's connected **system account**, so a doc shared with the organization ("anyone in National Trail Local Schools with the link") works. If that fails, the plugin falls back to the public export link. Setup:
  1. The OAuth 2 service must have a connected system account in the same Google Workspace domain as the students. Use a dedicated account (e.g. a `moodlesystem@` address) rather than a person's account.
  2. The Google Cloud OAuth client must list `https://<your Moodle address>/admin/oauth2callback.php` under **Authorized redirect URIs**, and the Google Drive API must be enabled in that project. A cloned sandbox needs its own address added, or reconnecting fails with `redirect_uri_mismatch`.
  3. Choose the service in this setting, purge caches, then go to Site administration -> Server -> OAuth 2 services and reconnect the system account. The plugin's `aiproofreader_oauth2_system_scopes()` callback adds the read-only scope `https://www.googleapis.com/auth/drive.readonly` for that service only.
  4. To troubleshoot, turn on DEVELOPER debugging and submit a link. A message such as `Drive API export of <id> returned HTTP 404` means the system account cannot see the doc.

Site-wide, controlled from **local_aiproofreaderreport**'s settings (not from this plugin):
- **Survey on/off** - off by default. While off, no survey questions are shown to anyone, and this plugin runs in feedback-only mode.
- **Per-question show/hide and custom wording** - for each of the 5 student and 6 teacher survey questions (plus each side's free-text box).
- **Google Doc text retention** - off by default. The text of a submitted Google Doc is always fetched briefly so the AI can process it, then cleared back to just the link afterward unless this is turned on.

## Accessibility

The activity description and each AI feedback section (Grammar and Spelling, Assignment Specifics, AI notes on your revision) include a "Read aloud" button that uses the student's own browser's built-in text-to-speech engine (the Web Speech API) - no server-side audio generation, external AI provider, or file storage involved. Voice quality depends on the browser/OS; the buttons hide themselves automatically on browsers with no speech synthesis support.

## Known limitations

- No automated PHPUnit or Behat tests.
- The "Hide grader identity from students" setting is stored but not yet enforced anywhere in the UI, since nothing currently displays grader identity to students in the first place.
- Google Drive submissions made by pasting a link must be readable by the plugin, or the submission is rejected at the form-validation stage. With the **Google OAuth 2 service** setting chosen, the doc must be shared with the organization ("anyone in your organization with the link"), with "Anyone with the link", or directly with the system account. Without it, only "Anyone with the link" works. A doc left as "Restricted" (shared only with specific people other than the system account) can never be read from a pasted link. None of this applies when the student instead selects the doc via the Google Drive file picker, since that downloads a copy through the student's own authenticated Drive connection.
- Google Docs selected via the file picker are downloaded as `.docx` at submission time (governed by the site's Google Drive repository configuration, under Site Administration -> Plugins -> Repositories); no live link back to the original Doc is stored, so `initialgdrivelink`/`finalgdrivelink` stay empty for submissions made this way.
- A draft that's abandoned before final submission (student never finishes) can leave fetched Google Doc text sitting in `initialtext` even with text retention off, since that text is only purged once the final-submission AI comparison step runs. The weekly cleanup task in local_aiproofreaderreport will eventually remove the whole submission row if the activity or student account is later deleted, but does not otherwise sweep abandoned drafts on a timer.
- The minimum length is only enforced at submission time for the online text type (a simple terminal-punctuation heuristic on the plain-text-converted content). File uploads and Google Drive submissions are accepted and flagged instead (in the student's feedback for drafts, on the grading page for final versions).
- Students are not required to change their draft before the final submission - a draft with no significant spelling or grammar problems can be submitted as-is. For every submission type the change check runs after submission: the teacher's grading page shows whether the final differs from the draft, and the AI comparison judges whether any changes were actually needed.
- Moodle's AI provider sends a site-wide "system instruction" with every Generate text request. Moodle 4.5's default says "Return the summary in plain text only", which is wrong for feedback and redaction; it was changed on our servers (Site administration -> General -> AI -> AI providers -> provider -> Generate text) to "Follow the user's instructions exactly. Return only the requested text, in plain text, with no greetings, commentary, or markdown formatting."
- A known first name followed by an unknown capitalised word on the same line (e.g. a friend "Thomas Wagner" who isn't in the course) is left to the AI to redact.
- The local places and organizations lists are matched in any letter case, so an entry that is also an ordinary word or part of a common phrase (for example "Trail", which would also match "Oregon Trail") is replaced everywhere it appears. Keep the code lists to unambiguous proper names, list a multi-word name in full, and put a local place that doubles as a common word, a person's name or a famous place on the "Local places for the AI to judge" list instead. Places and organizations not on the lists depend on the AI. After changing either list, run `cli/reset_redaction.php --reset` so existing copies are redone with it.
- Known-name redaction also replaces an ordinary capitalized word that happens to match someone's name (e.g. "Hope is important." when a teacher is Mrs. Hope) - over-redacting is the safer mistake for a public release. A name typed in lowercase without a title before it is left to the AI. Names shorter than 3 letters are not matched in code.
- Formatted (HTML) views are only produced for typed text and `.docx` files (including Google Docs, fetched as `.docx`). Legacy `.doc` uploads show the extracted text plus a download link. Images, headers/footers, footnotes and comments in Word documents are not shown in the formatted view, and list bullets/numbers are not reproduced.
- Assignment Import doesn't carry over the grade if the source Assignment uses a grading scale instead of points - AI Proofreader only supports point grading, so the maximum grade is left at its default and needs setting manually in that case.
- The nightly PII redaction task replaces the names of everyone enrolled in the course exactly, but other names (family, friends, people outside the course) still depend on the AI and are not guaranteed - it can miss a name, or occasionally over-redact something that isn't actually personal information (e.g. an unusual word it mistakes for a name). It is not a substitute for a human review pass before any writing is actually published; the stored per-submission placeholder count is meant as a quick spot-check aid, not a guarantee.

- Grade now is only offered for activities graded with points (not grade type "None"), and only after the due date when one is set - so partial credit for a draft can't be entered before the due date. A Grade now zero counts as "receiving a grade" for Moodle's "Receive a grade" completion condition, like any other grade; "Student must make a final submission" still requires the final submission.
- The due date and cut-off date are imported and stored but not enforced - students can submit at any time, which is also what lets a student graded with Grade now finish late.

## License

GNU GPL v3 or later. See <http://www.gnu.org/copyleft/gpl.html>.

## Author

Brian Pool

---

## Database dictionary

### `aiproofreader`
One row per activity instance.

| Field | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `course` | int | Course ID (FK to `course`) |
| `name` | char(255) | Assignment name |
| `intro` | text | Assignment instructions - shown to students, sent to the AI as the primary instructions |
| `introformat` | int | Format of `intro` |
| `allowsubmissionsfromdate` | int | Unix timestamp, 0 = not set |
| `duedate` | int | Unix timestamp, 0 = not set |
| `cutoffdate` | int | Unix timestamp, 0 = not set |
| `gradelevel` | char(2) | Grade level 3-12; also used to look up the target Lexile band via a fixed table in `lib.php` |
| `minlength` | int(2) | Minimum draft length: 0 = 3 sentences (default), 2-10 = that many paragraphs |
| `aiinstructions` | text | Additional AI-only instructions from the teacher - never shown to students |
| `aiinstructionsformat` | int | Format of `aiinstructions` |
| `submtext` | int(1) | 1 if online text submission is enabled |
| `submfile` | int(1) | 1 if Word file submission is enabled |
| `submgdrive` | int(1) | 1 if Google Drive link submission is enabled |
| `grade` | int | Maximum points for this activity; 0 means grade type "None" (not graded) |
| `hidegrader` | int(1) | Hide grader identity from students (stored; not yet enforced anywhere) |
| `completionsubmit` | int(1) | 1 if completion requires a final submission |
| `timecreated` | int | Unix timestamp |
| `timemodified` | int | Unix timestamp |

### `aiproofreader_submission`
One row per student per activity instance (no multiple attempts). Unique on (`aiproofreaderid`, `userid`).

| Field | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `aiproofreaderid` | int | FK to `aiproofreader` |
| `userid` | int | FK to `user` - the student |
| `status` | char(20) | `draft`, `feedbackpending`, `feedbackready`, `finalsubmitted`, or `graded` |
| `initialsubmissiontype` | char(10) | `text`, `file`, or `gdrive` |
| `initialtext` | text | Draft text - typed directly, extracted from an uploaded Word file, fetched from a pasted Google Drive link, or extracted from a Google Doc selected via the file picker |
| `initialtexthtml` | text | Draft with the student's formatting, as HTML: the editor HTML for typed text, or converted from the Word file / Google Doc (fetched as `.docx`). Null for legacy `.doc` uploads. Cleared along with `initialtext` when Google Doc text retention is off |
| `initialtextredacted` | text | AI-redacted, de-identified copy of `initialtext`, populated by the nightly PII redaction task (off by default) - never overwrites the original |
| `initialtextredactedat` | int(10) | When `initialtextredacted` was generated; null means not yet processed |
| `initialtextpiicount` | int(10) | Number of PII placeholders inserted into `initialtextredacted` |
| `initialgdrivelink` | char(255) | Draft Google Drive link, only populated when that submission was made by pasting a link (empty when made via the Google Drive file picker instead) |
| `initialtimesubmitted` | int | Unix timestamp |
| `feedbackgrammar` | text | AI feedback: Grammar and Spelling |
| `feedbackassignment` | text | AI feedback: Assignment Specifics |
| `feedbackgrammarredacted` | text | AI-redacted, de-identified copy of `feedbackgrammar` (grammar feedback) - same process as `initialtextredacted`; cleared when the grammar feedback is regenerated so it is redone |
| `feedbackgrammarredactedat` | int(10) | When `feedbackgrammarredacted` was generated; null means not yet processed |
| `feedbackgrammarpiicount` | int(10) | Number of PII placeholders inserted into `feedbackgrammarredacted` |
| `feedbackassignmentredacted` | text | AI-redacted, de-identified copy of `feedbackassignment` (assignment feedback) - same process as `initialtextredacted`; cleared when the assignment feedback is regenerated so it is redone |
| `feedbackassignmentredactedat` | int(10) | When `feedbackassignmentredacted` was generated; null means not yet processed |
| `feedbackassignmentpiicount` | int(10) | Number of PII placeholders inserted into `feedbackassignmentredacted` |
| `feedbacktimecreated` | int | Unix timestamp |
| `feedbackaimodel` | char(255) | Label identifying the AI model/provider that generated the feedback - see "AI model tracking" below |
| `finalsubmissiontype` | char(10) | `text`, `file`, or `gdrive` |
| `finaltext` | text | Final text, same sourcing as `initialtext` |
| `finaltexthtml` | text | Final version with the student's formatting, as HTML - see `initialtexthtml` above |
| `finaltextredacted` | text | AI-redacted, de-identified copy of `finaltext` - see `initialtextredacted` above |
| `finaltextredactedat` | int(10) | When `finaltextredacted` was generated; null means not yet processed |
| `finaltextpiicount` | int(10) | Number of PII placeholders inserted into `finaltextredacted` |
| `finalgdrivelink` | char(255) | Final Google Drive link, only populated when that submission was made by pasting a link (empty when made via the Google Drive file picker instead) |
| `finaltimesubmitted` | int | Unix timestamp |
| `aicomparison` | text | AI's narrative comparison of draft vs. feedback vs. final, shown to both student and teacher |
| `aicomparisonredacted` | text | AI-redacted, de-identified copy of `aicomparison` (AI comparison) - same process as `initialtextredacted`; cleared when the AI comparison is regenerated so it is redone |
| `aicomparisonredactedat` | int(10) | When `aicomparisonredacted` was generated; null means not yet processed |
| `aicomparisonpiicount` | int(10) | Number of PII placeholders inserted into `aicomparisonredacted` |
| `aicomparisontimecreated` | int | Unix timestamp |
| `comparisonaimodel` | char(255) | Label identifying the AI model/provider that generated the comparison - see "AI model tracking" below |
| `aifollowedscore` | int(2) | AI-generated 1-5 score of how well the student incorporated the feedback - teacher-only |
| `finalchanged` | int(1) | Whether the final text differs from the draft (ignoring whitespace and capitalization): 1 = changed, 0 = identical, null = could not be checked. Set at final submission and also passed to the AI comparison |
| `teacherfinalized` | int(1) | 1 = the teacher closed the assignment with "Finalize grade" at the end of the grading period, so the final version is a copy of the draft (the student did not submit it); 0 = the student made their own final submission, or has not reached that stage. Cleared by a return to draft or a later student final submission. Lets research reports separate teacher-finalized drafts from genuine revisions |
| `timecreated` | int | Unix timestamp |
| `timemodified` | int | Unix timestamp |

### `aiproofreader_studentsurvey`
One row per submission. Required before a final submission is accepted. Unique on `submissionid`.

| Field | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `submissionid` | int | FK to `aiproofreader_submission` |
| `q1overallfeedback` | int(2) | 1-5: was the overall feedback useful |
| `q2specificfeedback` | int(2) | 1-5: was the assignment-specific feedback useful |
| `q3usedfeedback` | int(2) | 1-5: did you use the feedback to improve your submission |
| `q4categoryhelped` | char(10) | `grammar`, `assignment`, or `both` - which feedback category helped more |
| `q5confidence` | int(2) | 1-5: confidence in the final version compared to the draft |
| `freetext` | text | Optional: what the AI feedback missed |
| `timecreated` | int | Unix timestamp |

### `aiproofreader_teachersurvey`
One row per submission. Required before a grade is accepted. Unique on `submissionid`.

| Field | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `submissionid` | int | FK to `aiproofreader_submission` |
| `graderid` | int | FK to `user` - the grading teacher |
| `q1overallfeedback` | int(2) | 1-5: was the overall feedback useful |
| `q2specificfeedback` | int(2) | 1-5: was the assignment-specific feedback useful |
| `q3usedfeedback` | int(2) | 1-5: did the student use the feedback |
| `q4feedbackfollowed` | int(2) | 1-5: was the feedback followed |
| `q5aiscaffold` | int(2) | 1-5: did the AI help scaffold the student |
| `q6aiaccuracy` | int(2) | 1-5: was the AI feedback accurate for this assignment |
| `freetext` | text | Optional: concerns about the AI feedback |
| `timecreated` | int | Unix timestamp |

### `aiproofreader_grade`
One row per submission - the teacher's grade and comments. Unique on `submissionid`.

| Field | Type | Description |
|---|---|---|
| `id` | int | Primary key |
| `submissionid` | int | FK to `aiproofreader_submission` |
| `graderid` | int | FK to `user` - the grading teacher |
| `grade` | int | Points awarded (0 for activities with grade type "None"). A row can exist while the submission's `status` is still `draft`/`feedbackpending`/`feedbackready` (Grade now, or kept after a return to draft) or `finalsubmitted` (submitted after grading, awaiting regrade) |
| `instructorcomments` | text | Instructor comments |
| `instructorcommentsformat` | int | Format of `instructorcomments` |
| `timemodified` | int | Unix timestamp |
