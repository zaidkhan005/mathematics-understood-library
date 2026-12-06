# How Mathematics, Understood teaches

This is the writing standard for every book in the library.

## 1. Speak to the learner plainly

- Write as a patient person explaining an idea to another person.
- Prefer everyday words. Explain a technical word when it first appears.
- Use short sentences and short paragraphs.
- Explain one new idea at a time.
- Do not use academic language just to sound formal.
- Do not repeat the same idea in several paragraphs.

## 2. Let the learner do something

A chapter must not be a long speech followed by a large exercise sheet.

Use small activities throughout the lesson:

- Ask the reader to predict what will happen.
- Ask a quick question before showing the explanation.
- Invite the reader to fill in a missing step.
- Ask the reader to find and fix an error.
- Give a small puzzle or real-life decision.
- Ask the reader to explain an answer in their own words.

On GitHub, use expandable answer reveals:

<details>
<summary>Check your answer</summary>
<p>Put a short explanation here. Do not reveal it before the learner opens this section.</p>
</details>

Use these often enough to keep the reader active, but do not add a meaningless activity after every paragraph.

A GitHub `<details>` reveal is a useful, lightweight interaction, but it is not an automatic quiz. Do not describe a chapter as fully interactive when it only contains answer reveals. When a book needs instant answer checking, hints that respond to a learner's attempt or adaptive practice, build a small accessible HTML/JavaScript activity and link to it from the lesson. Keep the explanation and a no-script fallback in the book itself.

## 3. Keep chapters focused

- Merge closely related topics when teaching them together makes the idea clearer.
- Teach inverse operations together where useful: addition with subtraction; multiplication with division.
- Do not give a separate chapter to a tiny topic unless it has enough depth to deserve one.
- Keep each explanation as short as it can be without losing the reason why the method works.
- Use one clear worked example before asking the learner to try a similar one.
- Move advanced details to the book where they naturally belong.

## 4. A useful lesson rhythm

A normal section should follow a pattern like this:

1. Start with a simple question, example or everyday situation.
2. Explain the idea in plain language.
3. Show one worked example.
4. Let the learner try a short task.
5. Offer an expandable answer with a reason.
6. Move to a slightly harder example or a new use.

Do not force this exact pattern when another order teaches the idea better.

## 5. Show the reason, not just the rule

Do not say only “carry the 1” or “borrow from the next column”. Explain what is happening to the value. For example, ten ones can be exchanged for one ten. Keep the explanation short and visible.

## 6. Use problems carefully

- Questions should test different kinds of understanding, not repeat the same calculation with changed numbers.
- Include explanation, error-spotting, method choice, practical problems and new situations.
- Group end-of-chapter questions by topic. Within each topic, use three stages: Level 1 — Core practice, Level 2 — Independent practice and Level 3 — Challenges.
- Core practice checks whether the learner understands the idea and can use it in a familiar situation.
- Independent practice develops fluency, method choice and the ability to work without step-by-step prompting.
- Challenges focus on reasoning, unfamiliar problems, error detection, explanation, investigation and creating examples.
- Each topic should progress from core understanding to independent use and then deeper reasoning.
- Make the progression real: do not place a routine question in the Challenge level merely to fill a count.
- Keep each question's hint, answer and worked solution matched when questions are reordered.
- Put the topic heading before the difficulty levels so learners can practise one topic at a time.
- Use difficulty levels within each topic; do not mix unrelated topics into a single difficulty block.
- There is no fixed target number of questions. Include enough practice for understanding, fluency and transfer, but never pad a chapter to reach a count.
- Include questions that ask learners to draw, label, interpret, compare or correct diagrams when those representations are part of the idea.
- Do not keep a question merely to reach a target count; every question should teach, test or deepen something.
- Keep the problem set separate from hints, answers and full solutions.
- The learner should be able to attempt all questions before opening any help.
- Full solutions should show the important step, but should not become another long chapter.

## 7. Keep the reader in control

The learner should be invited to predict, test, disagree, check and explain. Never ask them to accept a rule just because the book says so. Show why it works and when it can be used.

## 8. Teach visually

Mathematics is not only a subject to read. Learners need to see relationships, build representations and move between pictures, diagrams, words and symbols.

- Visual teaching is a core part of every chapter, not an optional decoration.
- For each important idea that has a useful visual representation, include a clear figure near the explanation. There is no fixed number of figures; use as many as the mathematics genuinely needs.
- Choose the representation that explains the idea: number lines, place-value charts, part-whole diagrams, arrays, area models, fraction bars, geometric constructions, coordinate diagrams, tables, charts and graphs.
- Refer to the figure in the lesson and explain what the learner should notice. Do not place unexplained pictures in the chapter or collect all figures at the end.
- Ask learners to draw, label, complete, interpret or critique diagrams themselves when doing so strengthens understanding.
- Prefer editable SVG for precise mathematical figures and labels. Use Mermaid for suitable relationships or processes. Keep figure source files in the relevant book's `figures/` directory.
- Every figure needs useful alternative text and a caption. Labels, units, axes, scales and plotted values must be mathematically accurate and legible on a phone screen.
- Use photographs or decorative illustrations only when they contribute meaning. A picture must not replace a precise mathematical diagram when precision matters.
- Ground diagrams in situations learners recognise when that helps: money, shopping, classroom supplies, food, journeys, measurements, gardens, buildings, sports or other everyday contexts. Explain what the quantities represent; do not attach a realistic noun to an otherwise unexplained symbol-only picture.
- Keep all figure labels, captions, objects and arrows separated by enough space. Review each SVG at its intended display width, including a narrow phone screen. Never allow text to cross a cell boundary, sit over another label or be clipped at the edge.
- Where a diagram is difficult to read in plain text, include a textual or numerical explanation as well so the idea is not locked inside the image.

## 9. Be honest

Do not call material learner-tested unless real learners have tested it. Mark self-checks as author checks. Do not claim a chapter is complete while important parts are missing.

## 10. The goal

The reader should spend less time reading long explanations and more time thinking, trying, checking and understanding.
