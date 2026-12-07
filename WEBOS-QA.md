# I Success in WebOS

Open **Learning → I-SUCCESS**. The app renders an egui practice window with WebGL and stores practice documents as UTF-8 TOML with the `.isuccess` extension. Build instructions and the browser API are in the [web crate README](apps/i-success-web/README.md).

## Practice catalog

The deployed component at `a2cc1582f55c` embeds the [catalog](content/catalog.toml). It contains 28 fixed Math questions in 18 skills. The next button cycles through each skill's existing questions.

| Grade | Skills | Questions |
| --- | ---: | ---: |
| Pre-K | 3 | 6 |
| Kindergarten | 3 | 6 |
| Grade 1 | 3 | 4 |
| Grade 2 | 3 | 4 |
| Grade 3 | 3 | 5 |
| Grade 4 | 3 | 3 |
| Grades 5–12, each | 0 | 0 |
| Adult learners and university | 0 | 0 |

The 28 prompts, answers and worked steps were reviewed. Pre-K covers dots, comparisons and shape sides. Several questions rely on reading text and typing digits. The Grade 1 make-ten and Grade 3 rectangle-area explanations show the calculation. Each Grade 4 skill has one question. Reading and writing, Science, and Engineering have no practice questions.

The [approved expansion plan](MATH-PRACTICE-PLAN.md) covers 980 items for approximate ages 2–12. The first local batch adds twelve Grade 1 questions across addition, place value, and subtraction. All existing question indices are preserved. The content and engine suites passed all 14 tests, including the check that every worked step leads to an accepted answer. The native UI test drew every question and worked step in the 40-question catalog.

## Close regression

Viewer `b3d7562df2dc` and all nine I Success payload files were verified against the release manifest. After startup, the app's focused canvas scrolled its window by 30 CSS pixels in desktop Chromium 158.0.8127.36 at 1360 × 850 and by 48 pixels in Galaxy S10+ Chrome 158.0.8127.92 at 411 CSS pixels wide. The Close button lay entirely above the visible window.

An isolated replay substituted the updated WebOS stylesheet. The app content inherited the height below the title bar. Window scroll stayed at zero and the Close button was visible and hittable at its normal coordinates on desktop and the physical phone. Untouched close, reopen, and immediate close followed by another launch passed on both. This is candidate evidence.

## Qualification scope

The desktop workflows are navigating the catalog, starting a problem, checking a typed answer, showing worked steps, advancing to another problem, saving and reopening a practice file, opening an invalid file and recovering, and closing with both clean and unsaved work. The phone baseline is to complete and check a problem, save it, close it with the visible X, and reopen the exact practice file through My files. The signed-in replay should reopen it in a fresh browser context.

## Lesson and file replay

Desktop Chromium opened **Pre-K → Count up to 5**, checked an incorrect answer, displayed the worked step, corrected the answer, then advanced and answered the second problem. Closing unsaved work showed the discard prompt. Cancel kept the problem and score. Saving the bare name `Counting practice QA` added `.isuccess`. Open in My files reopened the byte-identical document with the second problem, answer 5, and score of 1 correct in 2 attempts.

The physical S10+ opened the same skill and checked an answer. Tapping the answer field opened Android's software keyboard and left the Check button reachable. Android input entered the digit while the keyboard was visible. The close prompt, cancel, bare-name save, close, and My files reopen passed. The exact saved bytes recorded the first problem, answer 3, a correct verdict, and the session score.

[Physical S10+ practice reopened from My files](docs/webos-qa/s10-counting-reopened.png)

## Assembled preview

The assembled preview keeps the deployed curriculum WASM. It assigns the Close layout fix to the browser app bundle and uses the WebOS palette for the file buttons and message. Button text measured 10.14:1 against its background.

A signed-in Chromium session answered the first counting problem and saved its exact `.isuccess` bytes. Fresh sign-ins to Chromium, Galaxy S10+ Chrome, and 820 × 1050 Chromium touch emulation reopened those bytes through My files and closed the app using the visible X. The phone's reopened result is shown in the [assembled preview screenshot](docs/webos-qa/s10-signed-counting-reopened.png).

Opening a malformed TOML practice file originally blanked the status because the browser wrapper expected an Error object, and the WASM loader returned a string. The updated wrapper displays that string. Chromium reproduced the malformed-file error, retained the previous answer, and used Save on the original path without changing its bytes. All eight documented desktop workflows have passed in isolated testing.

## Hosted release

Viewer `33310551cfdd54e4fa7d10bb770f555e2866f34d4c091beb3fd117e321c9727b` serves the fix from WebOS assembly `a87f1a5651e58bd9f096df7d4e0a9e158358d78a`. The hosted S10+ and desktop Chromium both checked a correct counting answer, saved a bare filename, closed the window by its visible X, and reopened the same document from My files. Their saved documents matched SHA-256 `a468f4b5f72ea452670012c78928347cd09c959cd3b5525bbdadb2755d4f25da`.

[Hosted practice reopened on the Galaxy S10+](docs/webos-qa/s10-counting-reopened.png)

The release verifier matched all 13 changed public paths and confirmed the running backend and account issuer.
