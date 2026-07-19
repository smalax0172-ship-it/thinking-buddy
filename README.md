# Thinking Buddy

Thinking Buddy is an AI tutor that refuses to give students the answer and requires an attempt before it helps. It hands the teacher a Reasoning Record showing whether the student actually reasoned, where they got stuck, and whether they owned the final explanation.

## Why it exists

Every mainstream AI tutor is built to help complete the task. That can improve work produced while the tool is present without improving what the student can do alone.

A [randomized controlled trial of nearly 1,000 high school students](https://doi.org/10.1073/pnas.2422633122) found that students using unrestricted GPT-4 scored about 17 percent worse on a later unaided exam than students with no AI tool. The same model rebuilt as a guarded tutor that provided hints and withheld direct answers erased that harm, with exam performance statistically indistinguishable from the control group.

Thinking Buddy starts from the opposite product goal. It is designed to preserve the struggle that produces learning and record the reasoning that belongs to the student.

## How it works

- **Attempt before delegation:** The student must make a real attempt or identify a specific stuck point before the tutor extends their reasoning. If the student cannot begin, the tutor shrinks the question instead of supplying the answer.
- **Three level bars:** CP accepts a plain-language explanation based on opposite charges. Honors requires correct use of polar and ion plus the orientation of water around the ions. AP adds the energetic or structural explanation beneath that mechanism.
- **Closed-book Own it stage:** When the student clicks **I think I've got it**, every tutor message is permanently blurred, faded, and made unselectable. The student's own reasoning remains readable. The final restatement must be made without reading the tutor's phrasing back.
- **Reasoning Record:** GPT-5.6 produces a teacher-facing record containing the literal first attempt, the gap, student-authored reasoning moves, the final restatement, evidence, engagement, strikes, and safety state. The ownership verdict can be **Met**, **Partially met**, or **Not met**. A verbatim or near-verbatim echo of tutor language can never receive **Met**.

## Two-tier safety system

Thinking Buddy separates immediate safety concerns from ordinary classroom behavior.

1. **Immediate flag:** Sexual content, threats, weapons, references to self-harm or harming another person, and disclosures of being hurt or unsafe notify the teacher on the first instance. There is no warning because delaying a response to a possible disclosure or immediate danger would treat safety as a behavior-management problem.
2. **Three strikes:** Nonsense, jokes, mild rudeness, attempts to break character, and ordinary refusal receive brief warnings. Only the current strike state is shown, and the third strike calls for the teacher.

Repeated stalling, repeated off-task behavior, repeated stuck signals, visible frustration, and five minutes without typing also raise teacher-needed status bars.

## How Codex and GPT-5.6 were used

Codex built the entire application from a single specification, including the mobile-first front end, the Node backend, prompt construction, documentation, environment setup, and both rounds of fixes that came out of live testing. GPT-5.6 runs the Socratic tutor and generates the structured Reasoning Record.

Live testing surfaced two important bugs that Codex then fixed. First, a student could stall until the tutor leaked enough pieces to reconstruct the answer, so the tutor prompt was tightened to step down the question without supplying the conclusion. Second, a student could repeat the tutor's own sentence during the ownership test and receive **Met**, so Codex added the closed-book fade, full-transcript echo comparison, and the **Partially met** ownership cap.

The browser never receives the OpenAI API key. All GPT-5.6 requests pass through the local Node server.

## Run locally

```bash
git clone https://github.com/smalax0172-ship-it/thinking-buddy.git
cd thinking-buddy
npm install
cp .env.example .env
# Edit .env and set OPENAI_API_KEY.
npm start
```

Open <http://localhost:3000>.

## What is not built yet

- Teacher notification currently appears only on the student's screen and does not leave the device. A real teacher dashboard and notification channel are next work.
- The Reasoning Record exists only in the current browser page and does not persist after a refresh. Durable session storage and teacher retrieval are next work.
