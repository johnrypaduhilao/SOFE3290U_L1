# Lab 1 Rubric (draft)

> Draft for instructor review.

Lab 1 is marked out of **10 points**. Each student is marked individually.

## Where the 10 points come from

| Part | How many | Points each | Points |
| --- | --- | --- | --- |
| Required screenshots in the report | 10 | 0.5 | 5 |
| Written answers in the report | 2 | 0.5 | 1 |
| Video (**hard requirement**) | 1 | 2 | 2 |
| AI-use statement (**hard requirement**) | 1 | 1 | 1 |
| Answer to your TA's question (Checkpoint 9) | 1 | 1 | 1 |
| **Total** | | | **10** |

## Hard requirements: video and AI-use statement

The **video** and the **AI-use statement** are hard requirements. **If either one is missing, your submission is incomplete and none of it is marked** until the missing item arrives. The course late rules apply up to the date it arrives.

**Check before you submit.** Your TA may need 1 to 2 weeks to review submissions. If your video or AI-use statement is missing, you will only hear about it then, and by that time the late penalty may already be at its maximum. Open your video link in a private browser window, and check that the AI-use statement is at the end of your report, before you submit.

Your TA must also be able to open your GitHub repository (see "GitHub repository" below). Code that cannot be opened cannot be checked.

## Screenshots (10 x 0.5 = 5 points)

The lab manual tells you, at each checkpoint, which screenshot to take before you continue.

| Screenshot | Taken at | What it must show | Points |
| --- | --- | --- | --- |
| 1 | Checkpoint 1 | `mvn -v` showing Maven 3.9.x and Java 25 | 0.5 |
| 2 | Checkpoint 2 | `java -jar target/BinaryCalculator-1.0.0.jar` printing `Hello World!` | 0.5 |
| 3 | Checkpoint 3 | The program printing two binary numbers and their sum | 0.5 |
| 4 | Checkpoint 4 | The Javadoc page for the `Binary` class, with `add` visible | 0.5 |
| 5 | Checkpoint 5 | The jar-with-dependencies printing the local time and the sum | 0.5 |
| 6 | Step 7, before the fix | The two failing tests and `BUILD FAILURE` | 0.5 |
| 7 | Checkpoint 6 | The Surefire report with 12 tests and 0 failures | 0.5 |
| 8 | Checkpoint 7 | The program printing your name and student ID, and correct results for `or`, `and` and `multiply` | 0.5 |
| 9 | Checkpoint 8 | The Surefire report with your new tests passing (at least 3 per new function) | 0.5 |
| 10 | Checkpoint 8 | The Javadoc page for `Binary` with your three new functions | 0.5 |

A screenshot earns its 0.5 when it shows what the table asks for. It earns 0 when:

- it is missing, or it does not show what the table asks for (for example wrong results in Screenshot 8),
- it does not show the command and your folder path (terminal screenshots),
- it is edited, or copied from the manual or from another student.

Rules for the tests (Screenshots 7 and 9):

- The 11 tests that came with the lab must still be in `BinaryTest.java`, unchanged, and passing. Deleting, editing or disabling a test to make the build pass (including `@Disabled` or building with tests skipped) gives 0 for both screenshots.
- A new test counts only if it calls the new function and compares the result with an expected value you worked out by hand. A test that cannot fail, such as `assertTrue(true)`, does not count toward the 3 per function.

You may write `or`, `and` and `multiply` any way that gives correct results, including with Java's built-in number conversion.

## Written answers (2 x 0.5 = 1 point)

| Written answer | Written at | Question |
| --- | --- | --- |
| 1 | Step 7 | Why did the two tests fail, and why does uncommenting the block fix them? (2 to 4 sentences) |
| 2 | Checkpoint 8 | For each new function, how does it work and what does each of your test cases check? |

| Level | Meaning | Points |
| --- | --- | --- |
| Done | Clear, to the point, and covers everything the question asks | 0.5 |
| Partly done | Not concise, or misses points from the question | 0.25 |
| Not yet | Missing, or not in your own words | 0 |

Two students with the same wording both receive **Not yet** for that answer.

## Video (2 points, hard requirement)

The video must follow all of these rules. A video that breaks any of them counts as **missing**, which makes the submission incomplete.

- **Length:** about 3 minutes, 5 minutes at most. Anything after the 5-minute mark is not reviewed.
- **Camera on** for the whole video. If you prefer not to show your face, you may cover it, but the camera must stay on.
- **Your own voice:** you explain what is happening as you do it. Computer-generated voices are not accepted.
- **A real terminal, running live:** the video shows you running the commands and the output appearing. Screenshots, slides or pasted output do not count.
- **The link opens** without an access request.

The 2 points are given for what the video shows, 0.5 each:

| The video shows | Points |
| --- | --- |
| The build running and ending in `BUILD SUCCESS` | 0.5 |
| The program printing your name and student ID and the results of `add`, `or`, `and` and `multiply` | 0.5 |
| The tests passing, including the ones you wrote | 0.5 |
| The Javadoc page with the three new functions | 0.5 |

Anything shown after the 5-minute mark earns no points.

## AI-use statement (1 point, hard requirement)

Every report must end with an AI-use statement, as described in the lab manual. If you used no AI tools, the statement says so.

| Level | Meaning | Points |
| --- | --- | --- |
| Done | States which tools were used (or "none"), what they were used for, and what you checked or changed yourself | 1 |
| Partly done | Present, but one of those three parts is missing or too vague to understand | 0.5 |
| Missing | No statement. The submission is incomplete (see "Hard requirements") | Not marked |

Honest disclosure never costs marks. Saying you used AI does not lower your mark.

## Answer to your TA's question (Checkpoint 9, 1 point)

You answer one short question explaining one part of your own code or `pom.xml`. This is done in person during the lab, before you leave. If time runs out, your TA schedules a short online meeting with you instead. You answer live, without reading from notes or another screen.

| Level | Meaning | Points |
| --- | --- | --- |
| Done | Correct, clear and to the point | 1 |
| Partly done | Not concise, or misses points from the question | 0.5 |
| Not yet | No answer, or cannot explain the code | 0 |

This applies to everything you submit, whether or not AI helped write it.

## Checkpoints in the lab

During the lab your TA looks at Checkpoints 1 to 8 on your screen to follow your progress and give feedback. For Checkpoint 7, your TA gives you two binary numbers to put in `App.java`, rebuild and run. These checks carry no points of their own; the points come from the tables above. You may show several checkpoints at once.

## GitHub repository

- Keep your repository **private** and add your TA as a collaborator, so your TA can open it and other students cannot.
- It contains the whole project folder without the `target` folder, with the final `Binary.java`, `App.java` and `BinaryTest.java`.
- It has a `README.md` (or `directory.md`) at the top with your name and the links to your report and your video.
- The code that is marked is the last version pushed before the deadline. It must be the same code that appears in your report and your video.

## TA record sheet

One row per student.

| Student | Date | S1 | S2 | S3 | S4 | S5 | S6 | S7 | S8 | S9 | S10 | W1 | W2 | Video (2) | AI statement (1) | CP9 answer (1) | Total (10) | Repo opens | Feedback note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | | | | | | | | | | | |
