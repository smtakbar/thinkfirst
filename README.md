# Think First

Data Structures practice where the student must commit an answer before any hint or solution opens.

- `index.html`: the whole app (no build step, no dependencies, no server).
- `questions.js`: the question bank (30 questions, 6 topics, two hints and a worked solution each, plus diagrams for tree, graph and linked list questions, and a second-chance version of every question).
- `config.js`: the integrity-flag thresholds (seconds away, seconds to answer) in one place.
- `careers.js`: the career strength data (topic weights, six roles with one-line descriptions, four learning tracks, and the 63 stored topic combinations).
- `PRD.md`: the problem, metrics, decisions and pilot plan.

## Run it
Open `index.html` in a browser, or host the folder on GitHub Pages (Settings, Pages, deploy from the main branch, root folder).

## Data and privacy
No name, email or roll number is collected. Each student gets a random code in their own browser. Every question a student meets for the first time, and every second-chance result, is sent as one anonymous row. So is one row when a student starts a topic, one when they finish it, and one if they answer the optional feedback question (asked once, after the first finished topic). Each row goes to a Google Form (`CONFIG` at the top of the script in `index.html`). The form feeds a private Google Sheet that only the people it is shared with can open.

## Teacher sign in
The Teacher view and its menu button are hidden until a teacher signs in through the "Teacher sign in" link at the bottom of the page. All teachers share one login ID and password, given to them directly and not written in this repo. The page has no server, so the check runs in the browser against a salted hash (`TEACHER` in `index.html`). It keeps students out of the Teacher view but it is not strong security: someone who reads the code could get past it. The class data is protected separately by Google Sheet sharing. To change the password, replace the hash with PBKDF2-SHA256 of `id:password` using the salt and round count in `TEACHER`.

## Class sheet
- `Form Responses 1`: raw rows as they arrive.
- `Data`: the rows split into columns, with a header row (student code, topic, question id, question, kind, attempts, hints, solution shown, first try, quick guess, confidence, result, sure but wrong).
- Row kinds (column E of `Data`): `first` and `second` are answers. `start` and `finish` mark a topic begun and completed, once per student per topic, with the question count in column F. `feedback` holds the reply in column D and its value in column F (2 helped, 1 no difference, 0 annoyed). `retry` rows are repeat attempts at a question (retry, repeat of a topic) and are never counted as first attempts. `survey` rows are the open feedback answers: the question number (q1 to q5) is in column C and the student's words in column D. The `Analysis` tab reads only `first` rows, so the other kinds do not change its numbers.
- `Analysis`: topics ranked hardest first, with the number of distinct students behind each row, and a dropdown in B12 that lists one topic's questions hardest first with the share who needed the solution and the count who were sure but wrong. To the right (columns I to L, same topic order): students who started and finished each topic, students who finished at least 2 topics, and the feedback replies. Columns N to P: students who attempted (answered at least one question) in total and per topic, and that as a share of all students who opened any topic.

Set `formAction` and `formEntry` to empty strings to switch collection off.

## Preview mode
Open the page with `?preview` at the end of the address (the Teacher view has a link) to try the student view without adding rows to the class sheet. A banner says so, nothing is sent, and progress is kept on that device under a separate key (`thinkfirst.preview`), so a real student record on the same browser is left alone. Use it for demos and checks after a change.

## Starting and resuming
- Home has one main button above the topic list: "Start with Arrays and Searching" for a new student, "Continue (topic): N questions left" for a student who left a topic part way, and the next untouched topic after that. It disappears once every question has been met.
- Opening a topic that was left part way serves only the questions not met yet, numbered after the ones already done (for example "Question 3 of 5"). The result screen counts the whole topic from the latest try at each question. A finished topic opened again serves all of its questions, as before.
- On the first try, Commit answer needs an answer and a confidence. When only the answer is chosen, the line under the button says "Now choose how sure you are. Then Commit answer opens." and the confidence control is outlined, so the greyed-out button never looks broken.
- The `finish` row is sent as soon as every question in the topic has been met, before the second chance is offered, so a student who leaves during the second chance still counts as finishing. Before 15 Dec 2026 it was sent only from the result screen or Change topic, so completion figures from before that date can read slightly low.

## Tests
Run with `node tests/e2e.js "$PWD"` (Playwright). A Playwright run covers the full flow on a phone-sized screen and the Teacher view on a desktop screen: 143 of 143 checks passed on 23 Nov 2026 (locks before commit, hint and solution unlock rules, second chance, stored records, report numbers, rows sent to the class form, teacher sign in and sign out, diagrams, topic start and finish rows, the feedback question, the overall progress line, Try again and Change topic, a different question on every second chance, My report updating on every repeat try, the aced-topic rule, the strength message for one, two and six topics, the roadmap shown only from two aced topics, all 63 role combinations checked against the written rule, green completed cards, no duplicate rows on a repeat). Checks added on 15 Dec 2026 for the start button, the confidence prompt, resuming a topic, the finish row on leaving during the second chance, and preview mode have not been run in Playwright yet: that build environment had no browser. The same flows passed 52 of 52 checks in a jsdom run that day.

## Adding questions
Append objects to `TF_QUESTIONS` in `questions.js` in the same shape. Keep ids unique and never reuse an id. Diagrams are optional: `fig` shows with the question and `whyFig` shows with the solution (the comment at the top of `questions.js` gives the shapes). A question diagram must not show a step the student is asked to work out.

## Career strength message
A topic counts as aced when the student has finished it and, for every question in it, the solution was never shown, no more than one hint was opened and "Guessing" was not chosen on the first answer. It reads the stored first-try records, so second-chance results do not change it, a repeat never removes an earned result, and students who finished topics earlier qualify the next time they open the app. For the aced topics so far the app shows "You could be great at ..." with one or two roles and a one-line description of each, on the topic result screen and on My report. From two aced topics My report also offers a collapsed "Skills and technologies to develop" list. It is computed on the device from stored results: nothing new is sent or collected, and no links or job listings are shown. It is a sourced mapping of skills to roles, not a prediction of a career. The weights and rule are written at the top of `careers.js`.

## Student feedback
Home shows one line to every visitor: "If you have attempted the quiz, we would value your feedback: five short questions. New visitors can ignore this." Only a student who has answered at least one question sees the "Give feedback" button, and the form cannot be opened without that. It has five open questions, each answer is optional, capped at 400 characters, sent once per student with no name, and read in the Analysis tab of the class sheet.

## Build log
Think First is built while taking a product management course and updated as lessons arrive. The dated list of changes, one or two sentences each, is in section 11 of `PRD.md`.

## Retry, pop-up and integrity log
- **Report.** After a student finishes a topic, My report shows one generic career line (what Data Structures skills are used for). The personalised message and roadmap keep their rules. Each topic with questions that blocked the unlock gets a "Retry this topic" button, and the weakest topic is marked.
- **Retry** re-serves only the questions where a solution was shown, more than one hint was used, or "Guessing" was chosen, as a different version of each. The unlock conditions are unchanged, and for each question the first try or any later retry can meet them. Retry rows are sent as `retry`.
- **Pop-up.** A student who has finished a topic but is not unlocked sees one pop-up per browser session naming the exact blockers, with Retry now and Not now. It never blocks the report.
- **Integrity log.** Each attempt records copy or cut events on the question, seconds away from the tab (tab hidden or window blurred), seconds to the first answer and the attempt number. An attempt is flagged when there was a copy or cut AND more than 20 seconds away AND a correct answer under 10 seconds after returning (thresholds in `config.js`). Flags are for the teacher only: nothing is blocked, and copy, right-click and selection are not disabled. Screenshots are not detected. The start screen says: "Activity such as copying and switching tabs is recorded to keep results fair."
- **Sheet.** Answer rows now have 18 fields (columns N to R in Data: copy events, seconds away, seconds to first answer, attempt number, flagged). The Analysis difficulty uses first attempts only and leaves out retries and flagged attempts, and a Flagged attempts column counts flagged attempts per topic.
