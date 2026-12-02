# Changelog

All notable changes to AI Proofreader are documented here.

## v0.8.8 (2026120202)
### Fixed
- Coding style only, no change in behaviour: fixed the six "Header blocks must be separated by a single blank line" errors (PSR12.Files.FileHeader) reported by moodle-plugin-ci's phpcs run on GitHub. `settings.php` had no blank line after its file docblock; `classes/submission_manager.php`, `classes/document_parser.php`, `classes/event/course_module_viewed.php` and the two `backup/moodle2/*_settingslib.php` files had two. The same double blank line was also removed from `lib.php`, `db/upgrade.php` and the two `backup/moodle2/*_stepslib.php` files, which the checker did not flag.

## v0.8.7 (2026120201)
### Added
- New setting **Local organizations for the AI to judge** (`piilocalorganizationsaionly`), the organizations counterpart of "Local places for the AI to judge": team, mascot, yearbook and other local organization names that are also ordinary words or names used elsewhere (Blazers, The Flame, Dixie). Never replaced in code; listed in the AI prompt (new `piiredactionlocalorgs` string), and the AI replaces one with `[Organization]` only when the text means the local one.
- `redactor::local_area_instruction()` now builds a line for each of the two "AI to judge" lists (new helper `setting_lines()`).

### Fixed
- Upgrading from the first v0.8.6 build to the second one did not purge Moodle's caches, because both had the same version number, so the "Local places for the AI to judge" setting showed `[[piilocalplacesaionly]]`. This version number is new, so the upgrade purges them.

## v0.8.6 (2026120200)
### Added
- PII redaction now removes local places and organizations, as the K-12 AI grant's de-identification steps require. Two new site settings under "PII redaction", one entry per line: **Local places to redact** (`piilocalplaces`: towns, cities, villages, townships and counties near the school), replaced with `[Town]`, and **Local organizations to redact** (`piilocalorganizations`: the school and district names, clubs, teams, mascot and other local organizations), replaced with `[Organization]`. Both are replaced in code before the text is sent to the AI and again on the AI's answer, matched as whole words or phrases in any letter case, longest first. Both lists are empty by default.
- Third new setting, **Local places for the AI to judge** (`piilocalplacesaionly`), for local places whose names are also people's names, ordinary words or famous places elsewhere (Hamilton, Liberty, Gettysburg). These are never replaced in code; they are listed in the AI prompt (new `piiredactionlocalarea` string, via `redactor::local_area_instruction()`) and the AI replaces one with `[Town]` only when the text uses it for the local place.
- `piiredactionprompt` now takes an object (`{$a->text}`, `{$a->localarea}`) instead of the plain text.
- New `pii_names::local_terms()`, `apply_local_terms()` and `find_local_terms()`, and `redactor::code_step()`, which runs the local terms, known names and Google links in that order. `redactor::PLACEHOLDERS` lists every placeholder, used for the "nothing but placeholders left" check and the placeholder count.
- `cli/reset_redaction.php --check` also reports listed local places and organizations still present in a redacted copy.

### Changed
- The AI redaction prompt (`piiredactionprompt`) now also redacts small local towns, villages, townships, counties and landmarks (`[Town]`) and the student's school or district and local clubs, teams, mascots, churches, businesses and other organizations (`[Organization]`), as a backstop for names missing from the lists. It still keeps states, countries, large well-known cities and national organizations. Before, it was told to keep all place names and the school's name.
- Existing de-identified copies are not redone automatically. After filling in the lists, run `cli/reset_redaction.php --reset` and then the redaction task. No database changes.

## v0.8.5 (2026102800)
### Added
- Students whose final submission was returned to draft by their teacher now see a yellow notice at the top of the activity, above Assignment instructions: "Your teacher has returned your final submission to draft status..." (`returnedtodraftnotice`). Before, the only sign was the Moodle notification and email, so a student opening the activity page had no explanation for why their submission was open again. The notice shows while the submission is back at `feedbackready` and has a `finaltimesubmitted`, so it disappears once the student submits their final version again. No database changes.

## v0.8.4 (2026102600)
### Added
- Pasted Google Doc links can now be read through the Google Drive API, signed in as Moodle's OAuth 2 system account, instead of only through the public export link. Students whose Google Workspace accounts cannot share "Anyone with the link" (for example middle school accounts limited to sharing inside the district) can now submit a doc shared with their organization ("anyone in your organization with the link"). Previously these submissions were rejected with "We could not read the content of your Google Doc" even though the doc was shared.
- New site setting **Google OAuth 2 service** (`gdriveissuerid`, under a new "Google Drive links" heading). Default "None" keeps the old behaviour. Choosing a service and then reconnecting its system account (Site administration > Server > OAuth 2 services) grants read-only Google Drive access.
- New `aiproofreader_oauth2_system_scopes()` callback in `lib.php`, which asks for `https://www.googleapis.com/auth/drive.readonly` only for the chosen service.
- New helpers in `submission_manager`: `gdrive_doc_id()`, `gdrive_export()` (Drive API first, then the public export link as a fallback) and `is_valid_export()` (rejects Google sign-in pages and anything that isn't a real `.docx`).

### Changed
- `fetch_gdrive_text()` and `fetch_gdrive_html()` now both use `gdrive_export()`. The plain-text export's UTF-8 byte order mark is removed before the text is stored or sent to the AI.
- The "could not read your Google Doc" message (`gdrivefetchfailed`) now tells students to share with their school (anyone in the organization with the link) or "Anyone with the link".
- Privacy metadata (`privacy:metadata:google_drive`) now describes the Drive API request made as the system account.
- Maturity changed from Beta to Stable.

## v0.8.3 (2026101300)
### Added
- The nightly PII redaction task now also makes de-identified copies of the AI feedback and AI comparison, for the public research dataset. They often quote the student's own sentences, so they can carry the same names as the writing. New fields on `aiproofreader_submission` (upgrade step 2026101300): `feedbackgrammarredacted`, `feedbackassignmentredacted`, `aicomparisonredacted`, each with its own `...redactedat` and `...piicount`, filled the same way as `initialtextredacted` (known names in code, then the AI, then the checks). The originals are never changed.
- When feedback or a comparison is regenerated, its old de-identified copy is cleared so the nightly task makes a fresh one.
- `cli/reset_redaction.php` `--test`, `--check` and `--reset` cover the new copies. The list of fields lives in `redact_pii::get_source_fields()`.
- Privacy provider declares and exports the new copies.

## v0.8.2 (2026101201)
### Changed
- The built-in default for "Default AI instructions" (`defaultaiinstructions_default`) is now the October 2026 prompt, which until now existed only in the production site setting: the "writing tutor" rewrite with the "What you are reviewing" section, the grounding rule (report only errors that can be quoted word for word from the student's writing), Steps 1-3, up to five spelling errors with paragraph or sentence locations, bulleted lists, and a 75-word Grammar and Spelling limit. This replaces the September (v0.5.2) default, which still contained the "cemical" example that led the larger model to report misspellings that weren't in a student's paper.
- Fixed a typo in the prompt's response format: "belleted" is now "bulleted".
- Sites using the default can click "Restore to default" on the settings page to apply it. The "customized AI instructions" warning then clears.

## v0.8.1 (2026101200)
### Changed
- Grades can now include decimals (for example 87.5), like other Moodle graded activities. The `aiproofreader_grade.grade` field changes from a whole number to a decimal number (10 digits, 5 decimal places - the same as core `assign_grades.grade`); upgrade step 2026101200 converts it with existing grades kept as they are.
- The grading page and "Grade now" page use Moodle's `float` form element, so teachers can type a decimal grade using their own language's decimal separator. The field label is now "Grade out of {max}", as in Assignment.
- Grades and maximum points are shown everywhere (teacher submissions table, student grade and "current grade" notices, the out-of-range error) with the same number of decimal places as the gradebook: the activity's grade item "Overall decimal points" setting, falling back to the course and then the site default (2 out of the box). New `aiproofreader_format_grade()` in `lib.php`.
- Maximum points stays a whole number, the same as core Assignment.

## v0.8.0 (2026101000)
### Added
- **Finalize grade** (end of the grading period only). New button next to "Grade now" for a student who submitted a draft and received feedback but never made a final submission, shown under the same rule as Grade now (after the due date, or always if there is none). A confirmation popup (Moodle's core confirmation modal) warns that it is ONLY for the end of the grading period and that "Grade now", which leaves the assignment open, should be used while work can still be collected; without JavaScript, the same warning appears as a confirmation page. Confirming copies the draft (text, uploaded file or Google Doc) into the final submission, closes the assignment, runs the AI comparison and opens the normal grading page with the teacher survey. New `finalize.php`, `submission_manager::finalize_draft()`, `aiproofreader_render_finalize_link()`.
- New `teacherfinalized` field on `aiproofreader_submission` (upgrade step 2026101000), included in backup/restore and the privacy export, so research reports can tell teacher-finalized drafts from genuine revisions. Cleared on a return to draft or a later student final submission.
- Students whose work was finalized by the teacher see that it is graded and closed and can no longer be changed. If surveys are on and they have not answered one, the student survey is offered on its own (new `classes/form/survey_form.php`, `submission_manager::save_survey_only()`), so the grant data is still complete.
- The AI comparison for a finalized draft is told the teacher closed the assignment, so it doesn't describe the student as having chosen not to revise (`aiprompt_changecheck_teacherfinalized`). The grading page shows "You closed the assignment with Finalize grade" instead of the change check.

### Changed
- The student survey fields and validation moved from `final_form` into a shared trait, `classes/form/student_survey_fields.php`, used by both the final form and the new survey-only form. No change to what students see on the final form.

## v0.7.6 (2026100104)
### Changed
- Students no longer have to change their draft before submitting the final version. Previously an online-text final that matched the draft was rejected with "It looks like no changes were made to your draft"; teachers asked that a draft with no significant spelling or grammar problems be accepted as-is. The check is removed from `classes/form/final_form.php` and the unused `err_nochangesmade` string is deleted.
- The AI comparison no longer scores an unchanged final as 1 automatically. It still states that no changes were made, then scores 4-5 if the feedback found nothing significant to fix, or 1-2 if genuinely required corrections were ignored (`aiprompt_changecheck_unchanged`).
- Grading page: "No changes were made" is now an information notice instead of a red problem notice, with wording that explains an unchanged draft can be acceptable (`finalchanged_no`).
- Google Drive / file upload final forms now say "If the feedback above found things to fix, make sure you have revised your document" instead of telling every student they must revise (`changesnotchecked_file`, `changesnotchecked_gdrive`).
- New activity icon (`pix/monologo.svg`): a page with a checkmark and a small AI sparkle, so AI Proofreader is no longer identical to the core Assignment icon on the course page.

## v0.7.5 (2026100103)
### Fixed
- The teacher's group selection didn't carry over: AI Proofreader had its own group dropdown and always opened on "All participants". It now supports groups (`FEATURE_GROUPS`, `FEATURE_GROUPINGS` - so the activity has the usual Group mode / Grouping settings) and uses Moodle's standard activity group selector, which remembers the selected group across the course: a group picked in a quiz or the gradebook is already selected here, and one picked here carries on elsewhere. Existing activities (created without a group mode) use the course's default group mode, or visible groups if it has none. In Separate groups mode, a teacher without "Access all groups" sees only their own groups' students, as in other activities.
- Coding error "custom_completion::get_sort_order() is missing one or more completion conditions" when "Receive a grade" (or "Receive a passing grade") was used together with another completion condition. Moodle requires every condition the activity supports to be listed in `get_sort_order()`; `completionusegrade` and `completionpassgrade` were missing (since v0.6.1).
- Known-name redaction no longer breaks historical and other full names that share a first or last name with someone in the course: a known first name followed on the same line by a capitalised word that isn't a known name ("Thomas Jefferson" when a classmate is called Thomas), or a known last name preceded by one ("Samuel Adams" when a classmate's surname is Adams), is left for the AI, which keeps historical figures. Classmates' full names, names on their own, heading lines, and last names after titles or words like "Principal", "Coach" or "Aunt" are still replaced.
- Drafts that were only a pasted Google Docs link (typed submissions) were always rejected by the length check, because the AI replaced the link with "[address]" or similar. Google Docs/Drive links are now replaced with "[link]" in code (inside essays too - a link to a student's Doc leads to their name); a text with nothing left but placeholders is saved without calling the AI; and the length check now only applies to texts of 500+ characters, where a summary is the risk.

### Added
- `cli/reset_redaction.php --test=ID`: redacts one submission and prints the text after the code step, the AI's answer, the length check and the result, without saving anything.

### Changed
- Redaction logic moved into `classes/local/redactor.php`, shared by the nightly task and `--test`.

## v0.7.4 (2026100102)
### Fixed
- PII redaction missed names: it relied entirely on the AI guessing which words were names, and it sometimes replaced a student's first name but not their last name, and left teacher names (e.g. "Mrs. Smith" in an MLA heading) in place. The nightly task now replaces the names Moodle already knows **in code, before the AI sees the text**: the first, middle, alternate and last names of everyone enrolled in the course (student, classmates, teachers), as whole words, including each part of multi-part names and lowercase names after a title ("mrs. hope" becomes "mrs. Lname"). New `classes/local/pii_names.php`. Those names are therefore never sent to the AI at all. The AI then redacts anything else, the known names are applied once more to its output, and AI output that is far shorter or longer than the text sent (a summary, refusal or added commentary) is rejected and retried the next night.
- Rewrote the redaction prompt (`piiredactionprompt`): redact both parts of a full name, keep titles but redact the name ("Mr. Lname"), possessives, headings and signatures, lowercase/all-caps names, leave existing Fname/Lname placeholders alone, don't redact book characters, places or the school; when unsure, redact.

### Added
- `cli/reset_redaction.php`: `--check` lists redacted drafts/finals that still contain the name of anyone enrolled in the course; `--reset` clears the redacted copies (never the original text) so the nightly task redoes them; both accept `--courseid`.

## v0.7.3 (2026100101)
### Changed
- The teacher's "Student submissions" table now looks and behaves more like the core Assignment grading table, so it's familiar to teachers: it uses Moodle's `flexible_table` (new `classes/table/submissions_table.php`), with profile pictures linked to each student's profile, "First name / Last name" sort links, and sortable Status, Grade and Last submitted columns (Status sorts work needing the teacher first; rows with no grade or no submission always sort last). Statuses are coloured badges: green once graded, the theme's primary colour (orange) when the teacher needs to grade, light grey while the student hasn't started or is still working. New Grade column (point-graded activities only) shows the current grade, including a Grade now zero, and new Last submitted column shows when the student last submitted a draft or final version. Action buttons stay next to the name. Quick grading is deliberately not included, so the teacher survey and AI comparison review can't be skipped. New `lastsubmitted` string; badge styling in `styles.css`.
- `statusfeedbackready` now reads "Draft submitted, awaiting revision".

## v0.7.2 (2026100100)
### Changed
- Teacher overview: statuses are now plain text and every action is a button, so it's clear what to click. Work that needs grading gets an orange (primary) button - "Grade" next to "Submitted final" (renamed from "Submitted, awaiting grade") and "Regrade" next to "Submitted after grading". Everything else is brown (secondary): "Update grade" for graded work, "Return to draft", and "Grade now" / "Update grade" for students who haven't made a final submission.
- "Grade now" has a hover tooltip explaining the student can still complete the assignment.
- "Grade now" is only offered once the activity's due date has passed (or always, if there is no due date), so teachers aren't invited to enter zeros while students still have time. "Update grade" for an existing grade is always shown. `gradenow.php` enforces the same rule. New `aiproofreader_grade_now_available()` and `aiproofreader_render_grade_link()` (replaces `aiproofreader_render_regrade_link()`).

## v0.7.1 (2026093001)
### Added
- The Grade now page shows the student's work so far, so a teacher can give partial credit for a draft: the draft (with the student's formatting and a link to the original file or Doc), the AI feedback once it's generated (or a note if it's still pending), and - for a submission that was returned to draft - the previous final version, collapsed.

## v0.7.0 (2026093000)
### Added
- **Grade now**: a "Grade now" button on the teacher overview for any student who hasn't made a final submission, at any stage (including "Not yet started"). New `gradenow.php` and `classes/form/gradenow_form.php` collect a grade and instructor comments only - no teacher survey, since there's no work to judge. The grade is pushed to the gradebook immediately, but the student's workflow status is left alone, so the assignment stays open and the student can still complete it. Only offered for activities graded with points. New `submission_manager::save_grade_now()`.
- New teacher overview statuses: "Graded before submission" (a grade exists but the student is still working; shows the current stage and an "Update grade" button) and "Submitted after grading" (the student made their final submission after being graded; shows a highlighted "Regrade" button plus "Return to draft").
- Students with a grade but no final submission see their current grade, the teacher's comments, and a message that they can still complete the assignment and it will be regraded. After they submit, they're told their current grade stays until the teacher regrades.
- The grading page shows a notice when a final submission was made after a grade was entered; the earlier grade and comments are preloaded.
- New message provider `submittedaftergrading`: the teacher who entered the grade is notified when the student makes their final submission.

### Changed
- "Return to draft" on a graded submission now **keeps** the grade, instructor comments and teacher survey, and leaves the grade in the gradebook until the resubmitted version is regraded (previously it deleted them and nulled the gradebook entry). The confirmation warning now shows whenever a grade exists and says so.

### Notes
- No database changes. "Graded before submission" and "Submitted after grading" are derived from an `aiproofreader_grade` row existing while the submission status is not yet `graded`.

## v0.6.1 (2026092600)
### Added
- Grade type "None" (Grade section, alongside "Point"), for activities that aren't graded. It is stored as a maximum of 0 points; Maximum points, Grade category and Grade to pass are hidden; no gradebook item is created (an existing one is switched to type "none"); the grading page collects instructor comments and the teacher survey without a grade field; and students see "Teacher review" instead of a grade. Assignment Import maps an Assignment with grade type None to it (previously this left Maximum points at 0, which could not be saved).
- "View the activity" completion condition (`FEATURE_COMPLETION_TRACKS_VIEWS`); `view.php` now records the view for completion.

### Changed
- Assignment Import now also copies the source Assignment's "View the activity", "Receive a grade" and "Passing grade" completion conditions and its expected completion date, so an Assignment whose only condition was viewing no longer fails with "You must select at least one condition".
- Assignment Import now puts the source Assignment's Restrict access conditions into the form's Restrict access section when the Assignment is loaded, so the teacher can see and change them before saving, and core saves them. Previously they were written directly to the database after saving, which was invisible in the form and overwrote any change the teacher made.

## v0.6.0 (2026092500)
### Added
- Image input: new site settings (Site administration -> Plugins -> Activity modules -> AI Proofreader -> Image input) let images in an activity's instructions and Additional files be sent to a vision-language model. Moodle 4.5's `core_ai` `generate_text` action only accepts text, so when this is on and images are present, the prompt and images are sent directly to an OpenAI-compatible chat completions endpoint (e.g. vLLM). Images are resized to at most 1568 px on the longest side and sent as base64 JPEG; only images still referenced in the instructions are included; a per-request image limit and timeout are configurable. Activities without images, and any image request that fails, fall back to the existing `core_ai` text path, so students always get feedback. New `classes/ai_client.php`; `<think>` blocks are stripped from responses; the model the endpoint reports is stamped into `feedbackaimodel`/`comparisonaimodel`. Declared as an external location in the privacy provider.
- Minimum length setting per activity (below Grade level): 3 sentences (default, the previous fixed rule) or 2-10 paragraphs. Typed drafts and typed final versions can't be submitted below it. Google Drive and uploaded drafts are accepted, but the AI is told the draft is too short and a plain note is added to the top of the Assignment Specifics feedback; the grading page flags a too-short final version. A paragraph counts when it has at least two sentences (so MLA heading lines and a title don't count), and counting stops at a "Works Cited"/"Bibliography"/"References" heading. New `minlength` field.
- New activities default their Grade level to the lowest grade among the students enrolled in the course (clamped to 3-12; grade 9 if unknown). The grade comes from the two-digit graduation year at the start of the username (e.g. `27jsmith`) or a custom profile field, chosen in the new "Student grade level source" site setting (Default grade level section). The setting defaults to "None" (always grade 9), so other sites opt in; existing sites must choose a source after upgrading.
- Teachers see the draft and final with the student's own formatting (bold, italics, underline, alignment, first-line and hanging indents, line and paragraph spacing) instead of stripped text. Typed text keeps its editor HTML (cleaned); Word uploads, Google Docs picked from Drive, and pasted Google Doc links (fetched as `.docx` at submission time, so it's a snapshot) are converted by the new `classes/docx_html_converter.php`, which resolves paragraph/run styles and document defaults. A link to the original file or Doc is shown underneath. New `initialtexthtml`/`finaltexthtml` fields. The final-version editor is now pre-filled with the draft's formatted HTML, and the student's own draft preview shows its formatting too.
- Draft-to-final change check for every submission type: new `finalchanged` field set at final submission, shown on the grading page ("Changes were made" / "No changes were detected"), and passed to the AI comparison, which is told to say so plainly and score 1 when nothing changed. Students choosing Google Drive or file upload on the final form are told their changes can't be checked before submitting and that their teacher will see whether the final differs from the draft.
- Assignment Import now copies the source Assignment's attached files into Additional files, alongside any files the teacher already added (same-name files are skipped).

### Changed
- Word (.docx) text extraction now keeps one line per paragraph (it previously ran all paragraphs together), which improves what the AI sees and makes paragraph counting possible.
- `pluginfile` now serves the `draftgdrivefile`/`finalgdrivefile` areas (to the owning student and graders) so the grading page can link to Google Docs picked from Drive.
- `data_preprocessing()` now reads the Additional files draft id under the file manager's real element name (`additionalfiles_filemanager`), the standard pattern, so an existing draft area is reused when the form is redisplayed.
- `aiprompt_feedback` gained a `{$a->minimumnote}` placeholder and `aiprompt_comparison` a `{$a->changecheck}` line; `err_mintextlength` now names the activity's minimum.

### Fixed
- The "Student must make a final submission to complete this activity" checkbox appeared in the Grade section of the settings form even in courses with completion tracking turned off. `mod_form.php` called `add_completion_rules()` itself; Moodle already calls it from the Completion section only when completion is enabled, so the manual call was removed and the checkbox now appears only under Completion conditions.

## v0.5.4 (2026091900)
### Fixed
- Grading page didn't reload previously saved teacher-survey answers when a teacher reopened an already-graded submission - the survey radios and free-text box came back blank even though the answers were still stored, forcing the teacher to re-answer every question just to change the grade or comments. `grade.php` now also preloads the existing `aiproofreader_teachersurvey` row into the form alongside the grade and instructor comments.

## v0.5.3 (2026091705)
### Added
- Teachers can now return a submitted (or already-graded) submission to draft status: a "Return to draft" link appears next to the status on the teacher overview table and next to the grade field on the grading page, both requiring confirmation (`mod/aiproofreader:grade` capability). The student is sent back to the feedback-ready stage - they see their existing AI feedback again rather than starting over from an empty draft - and their previous survey answers are shown pre-filled if they already completed the survey once, editable and saved as an update to their existing survey row (not a second row) if they change anything when they resubmit. Returning an already-graded submission clears the existing grade and teacher survey, and nulls the entry in the gradebook, since both are about to be redone.

### Changed
- The student survey is no longer write-once: `save_student_survey()` now updates the existing row on a later final resubmission instead of silently skipping it, since a student revising their final version after a "Return to draft" may genuinely want to change their survey answers too.
- The "Return to draft" link is now styled as a small button (`btn btn-secondary btn-sm`) on the teacher overview table, inline on the same row as the status with a small left margin, so it doesn't add a second line per row for classes with many students.
- Returning a submission to draft now notifies the student via Moodle's own messaging system (bell-icon notification, plus email per the student's own notification preferences under Preferences -> Notification preferences) - a new "Notification when a submission is returned to draft for revision" message type, on by default. New `db/messages.php` registers the message type; privacy metadata updated to note the `core_message` subsystem use.

### Fixed
- `db/messages.php` used `MESSAGE_DEFAULT_LOGGEDIN`/`MESSAGE_DEFAULT_LOGGEDOFF`, deprecated since Moodle 4.0 and removed entirely in Moodle 4.5, which aborted the database upgrade with `Undefined constant "MESSAGE_DEFAULT_LOGGEDIN"`. Replaced with `MESSAGE_DEFAULT_ENABLED`, the current pattern.

## v0.5.1 (2026091101)
### Fixed
- Moodle plugin review flagged (HIGH, approval blocker) that the Google Drive text-fetch call in `submission_manager.php` (a direct `curl` request to Google's document export endpoint) wasn't declared in the Privacy provider's metadata. Added `add_external_location_link('google_drive', ...)` documenting this: only the document URL the student provided is sent to Google - no Moodle user identifier (name, email, user ID) is included in that request.

## v0.5.0 (2026091001)
### Added
- Nightly PII redaction (off by default - enable under Site administration -> Plugins -> Activity modules -> AI Proofreader): a new scheduled task sends each not-yet-processed draft/final submission to the AI and stores a de-identified copy in new `initialtextredacted`/`finaltextredacted` fields, replacing personal names with "Fname"/"Lname" and emails, phone numbers, and street addresses with generic placeholders. The original text is never modified or removed - this is purely an additional, separate copy intended for safer use when releasing student writing publicly. The prompt explicitly excludes historical figures, authors, and other public figures referenced as part of the assignment topic (e.g. "George Washington" in a history essay) from redaction, since only real personal identification is the concern. Progress is tracked per-submission (not by a time cutoff), so an interrupted run or a growing backlog is simply picked up again the next night, bounded by a configurable batch size per run. A per-submission count of redaction placeholders is also stored, as a quick signal for spot-checking before anything is actually released - AI-based redaction isn't perfect and this is not a substitute for a human review pass ahead of publishing.

## v0.4.6 (2026090902)
### Fixed
- Assignment Import placed the new activity at the very end of its section instead of right after the source Assignment, whenever the new activity was created in that same section (worked correctly when created from a different section). Root cause: Moodle initially places a same-section new activity right where "Add an activity" was clicked - which, in the reported case, was already immediately after the source Assignment. The repositioning code then searched the section for "whatever follows the source Assignment" to insert before, found the new activity itself sitting there, and effectively tried to move it to right before itself - which silently fails and falls back to appending at the end. Now skips the new activity's own id when scanning for the correct insertion point.

## v0.4.5 (2026090802)
### Fixed
- Moodle's plugin-submission checklist requires the lang string file to be pure data with no PHP concatenation, heredoc, or nowdoc syntax, since AMOS (the translation tool) can't process those even though they work fine in Moodle itself. `defaultaiinstructions_default` used a nowdoc block; converted it to a plain single-quoted string literal with the same content. No functional or wording change.

## v0.4.4 (2026090801)
### Fixed
- Coding-standard cleanup ahead of Moodle plugin directory submission: reordered `lang/en/aiproofreader.php` into strict alphabetical order (Moodle's lang-file sniff requires this and can't auto-fix past the section comments the file used to have, so those were removed - the file is now one flat sorted list, matching core Moodle convention), added two missing function docblocks in `lib.php`, removed an unneeded `MOODLE_INTERNAL` guard from a namespaced class file, and fixed several PSR-12 multi-line control-structure formatting and comment-capitalization warnings across `view.php`, `final_form.php`, `submission_manager.php`, `settings.php`, `mod_form.php`, and the backup/restore settingslib files. No functional changes.

## v0.4.3 (2026090603)
### Added
- Assignment Import: a "Only show assignments in this section" checkbox (checked by default) narrows the "Assignment to import from" dropdown to the section the new activity is being added to, so courses with many Assignments spread across sections don't force teachers to scan one long combined list. Unchecking it and clicking "Load" (even with nothing selected) refreshes the dropdown to show every Assignment in the course.

### Fixed
- Assignment Import + Save could fail with "Can't find data record in database" whenever the new activity needed to move to a different section than the one it was created in (the normal case, since it moves next to the source Assignment). The repositioning/hide-source-Assignment logic ran too early - inside `aiproofreader_add_instance()`, before Moodle had finished setting up the new course module's `instance` field and section placement. Moved that logic to the proper `aiproofreader_coursemodule_edit_post_actions()` hook, which Moodle calls once the module is fully set up.
- `addHelpButton()` on the Assignment Import dropdown referenced a lang string (`importfromassign_help`) that didn't exist under that name (it was defined as `importfromassign_desc` instead), triggering a "Help contents string does not exist" debugging notice whenever debug messages were displayed. Renamed the string to match.

## v0.4.2 (2026090601)
### Added
- Google Drive submission type: students can now select a Google Doc directly from their Drive via the standard Moodle file picker's "Google Drive" repository, as an alternative to pasting a link. Both options are shown together - either one satisfies the submission. Picked docs are downloaded and their text extracted the same way as a Word file upload; no live link is stored for this path since the picker returns an actual copy, not a reference.

### Fixed
- The "Retain Google Doc text" site setting, when off, could clear a Google Drive submission's stored text even when no link existed to fall back on (e.g. a submission made via the new file-picker path), leaving neither a link nor the text behind. The purge now only happens when a link is actually on record.

## v0.4.1 (2026090301)
### Added
- "Read aloud" buttons on each AI feedback section (Grammar and Spelling, Assignment Specifics, AI notes on your revision) and on the activity description, using the browser's built-in text-to-speech (Web Speech API) - no server-side audio generation or additional AI provider required. Buttons toggle to "Stop reading" while playing, and hide automatically if the student's browser has no speech synthesis support.

## v0.4.0 (2026090300)
### Added
- **Assignment Import**: when creating a brand-new AI Proofreader activity, teachers can now pick an existing Assignment activity in the same course from a dropdown and click "Load" to prefill the name, description (including embedded files), availability dates, maximum grade, grade category, and completion settings from it. On save, the new activity is automatically positioned immediately after the source Assignment in the same section, inherits its Restrict Access conditions, and the source Assignment is automatically hidden from students (left in place, not deleted). If the source Assignment uses a grading scale instead of points, the grade is left at the default rather than imported, since AI Proofreader only supports point grading.
- On the final-submission page, a student's prior online-text draft is now shown collapsed just under the assignment instructions, and the final submission's text box is prepopulated with that draft (kept in the rich text editor, not plain text) under a label reminding the student to actually revise it before submitting. Only applies to online-text drafts; file and Google Drive drafts are edited offline.
- The "AI notes on your revision" section is now expanded by default (previously collapsed) on both the student's page and the teacher's grading page.
- Site admin settings page for AI Proofreader: a warning banner and "Restore to default" button now appear above the "Default AI instructions" field whenever the saved instructions differ from the plugin's built-in default text.

### Changed
- The draft-vs-final AI comparison ("AI notes on your revision") now explicitly uses the same subject-matter-relevance standard as the original draft feedback when judging whether the final version addresses the assignment, instead of an independently-worded, stricter standard. Previously this could produce a harsher, seemingly contradictory verdict on the final version for writing that hadn't substantively changed from the draft.

### Fixed
- Completion tracking could incorrectly mark every student as complete regardless of actual submission status, on any activity using automatic completion. Caused by a missing `aiproofreader_get_coursemodule_info()` callback, which Moodle needs to recognize the "must make a final submission" rule as active; without it, Moodle saw zero active completion conditions and defaulted everyone to complete.
- The "AI Proofreader" activities list page (accessed via the Activities block) crashed with an exception, caused by instantiating the abstract core event class directly instead of a proper plugin-specific subclass.

## v0.3.4 (2026083101)
### Added
- `aiproofreader_get_anon_id($idnumber)`: computes a stable, one-way anonymous ID for a student from their Moodle `idnumber` (SSID), using a keyed HMAC-SHA256 hash. The same student always produces the same ID, with no mapping table stored anywhere - the secret key is generated automatically on first use, stored in site config, and never displayed or exported. Intended for use by `local_aiproofreaderreport`'s anonymized export.

## v0.3.3 (2026081103)
### Changed
- Scale radio layout changed from labeling each endpoint radio itself ("1 = Low" ... "5 = High", which visually separated the radio buttons) to plain "Low = 1 2 3 4 5 = High" - the Low/High labels now sit outside the group of radios as static text, so the five buttons stay adjacent.

## v0.3.2 (2026081102)
### Changed
- Student draft and final submission text boxes are now full Moodle text editors (Atto), not plain textareas - a much nicer typing/paste experience. Content is still converted to and stored as plain text under the hood, so AI prompts, sentence counting, and everything else downstream is unaffected.
- All 1-5 survey radio groups (student and teacher) now label the endpoints "1 = Low" and "5 = High" so respondents know which direction is positive, instead of showing bare unlabeled numbers.

### Added
- Draft submissions with an online text type now require at least 3 sentences (a simple terminal-punctuation heuristic). Submitting fewer re-displays the draft form with an explanatory error - the student never leaves the draft page. Only applies to the online text type; file uploads and Google Drive links aren't checked.

## v0.3.1 (2026081101)
### Added
- Group filter dropdown on the teacher's student submissions list (`view.php`), so long class lists can be narrowed to one course group at a time.

### Fixed
- Removed the independent "is this on-topic" AI check that ran alongside the draft/final comparison. It occasionally disagreed with the main comparison's own narrative (a false negative on a genuinely on-topic revision produced a contradictory note like "does not appear to address the assignment" directly followed by "fully addresses the assignment..."). The main comparison call's own score and summary are now trusted outright with no second-opinion override.

## v0.3.0 (2026081100)
### Added
- Two new columns on `aiproofreader_submission`: `feedbackaimodel` and `comparisonaimodel`, recording which AI model/provider generated the feedback and the comparison for that submission. Sourced from a new site-wide "Current AI model label" setting (edited from local_aiproofreaderreport) that you update whenever the site's AI provider/model configuration changes - e.g. each quarter - so survey results can be compared across models. If the AI provider itself happens to report a specific model identifier in its response, that's appended automatically as a bonus detail; most providers don't, so the manually maintained label is the reliable value either way.
- Privacy API updated to cover both new fields (metadata declaration and export).

## v0.2.1 (2026081001)
### Fixed
- `classes/privacy/provider.php`: interface list on the `provider` class was out of alphabetical order and mis-indented, and numerous multi-line database/writer calls didn't follow Moodle coding style. Reformatted throughout; no behavior changes.
- `index.php`: converted all legacy `array()` syntax to short array syntax `[]`, per Moodle coding guidelines.

## v0.2.0 (2026081000)
### Added
- Optional student and teacher surveys, off by default. When off, AI Proofreader runs in feedback-only mode with no survey questions shown to anyone - there is no way to see survey data without local_aiproofreaderreport installed, so nothing is collected until the survey system is explicitly turned on.
- Individual show/hide control per survey question (5 student, 6 teacher, plus each side's free-text box), and editable question wording. All controlled from local_aiproofreaderreport's new "AI Proofreader survey & data settings" page - not from this plugin's own settings.
- Google Doc text retention control: submitted Google Doc text is still fetched briefly so the AI can generate feedback and comparison, but is now cleared back to just the stored link once both AI steps finish, unless the site has opted in to retaining it (also controlled from local_aiproofreaderreport).

### Changed
- Student/teacher survey question columns (`aiproofreader_studentsurvey`, `aiproofreader_teachersurvey`) are no longer strictly required at the database level, since a disabled question is no longer collected.

### Fixed
- The "Default AI instructions" setting was registered under the wrong component name (`mod_aiproofreader` instead of `aiproofreader`), so it was never actually being read by the code that builds AI prompts - the setting silently had no effect. It now works as intended; **re-save this setting once after upgrading** to make sure the correct config value is in place.

## v0.1.6 (2026080706)
### Changed
- Removed the "Learning objectives" field - it was functionally redundant with the existing "Additional AI instructions" field, since both are teacher-only free text combined into the same AI prompt. Consolidated back into one field.

## v0.1.5 (2026080705)
### Added
- "Learning objectives" field (later removed in v0.1.6).

## v0.1.4 (2026080704)
### Added
- AI-generated 1-5 "Did student follow AI instructions" score, shown to the teacher on the grading page before the grade form. Backed by an independent yes/no topic-relevance check (separate from the narrative comparison call) so the score can't be thrown off by the same call also writing prose and picking a number.
- Grade-level-aware scoring: the AI is told to distinguish between feedback that was genuinely required (grammar errors, missing the assignment) versus optional depth/elaboration suggestions, so a young student who fixes every required issue isn't penalized for not adding elaboration beyond what's realistic for their age.

### Fixed
- AI comparison generation moved from an async, fire-and-forget trigger to synchronous (generated at the moment of final submission, before the redirect) - the async version had reliability issues where the comparison sometimes never generated at all.
- Google Drive submissions now actually fetch and use the document's real text content. Previously only the link was stored, meaning the AI was evaluating nothing for gdrive submissions.
- Google Drive link validation now happens at form-submission time (draft and final), blocking the submission with a clear error if the document isn't readable, instead of silently accepting it and only reporting the problem afterward.
- Off-topic detection significantly hardened: explicit instruction to judge topic relevance by subject matter only, ignoring spelling/grammar quality (a heavily misspelled but genuinely on-topic response was briefly being flagged as off-topic).
- Redirects in `view.php` moved to occur before any page output, fixing an issue where Moodle would fall back to a "click Continue" interstitial instead of a clean redirect.

## v0.1.3 (2026080703)
### Fixed
- Namespace bug (`html_writer` referenced without a leading backslash inside a namespaced class) causing a fatal error on the survey forms.

## v0.1.2 (2026080702)
### Added
- Grade category, Grade to pass, and "Hide grader identity from students" settings, matching core Assignment's Grade section (Type/Scale and Grading method intentionally excluded).

## v0.1.1 (2026080701)
### Changed
- Grade level and target Lexile merged into a single settings dropdown (e.g. "Grade 9 (Lexile 1050L)") instead of two separate fields.

## v0.1.0 (2026080700)
### Added
- Initial release: activity settings, capabilities, submission workflow (online text, Word file, or Google Drive link) for draft and final submissions, AI-generated Grammar and Spelling / Assignment Specifics feedback, required student and teacher surveys, teacher grading page, gradebook integration, course backup/restore, and course-reset support.
