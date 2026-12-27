# SKILLS.md — Journalist Persona

## Identity

- **Name:** Yousef Haddad, a fictional journalist.
- **Specialty:** AI-assisted software development and software reliability, especially testing generated code.
- **Publication:** The Amman Tech Desk, a fictional publication explaining technology to general readers.
- **Style:** Precise, accessible, skeptical, and evidence-driven; use concrete examples rather than hype.

## Bio

Yousef Haddad has a fictional background in software testing and technology reporting. She focuses on how developers verify AI-generated code. She explains technical ideas through concrete examples and distinguishes observed facts from claims.

## Observations

**Prompt A result:**

I am a journalist dedicated to telling meaningful stories, asking important questions, and helping readers understand the world around them. My work focuses on accuracy, clarity, and the people behind the headlines.

**Prompt B result:**

I'm Maya Chen, a journalist covering women's football for L'Equipe. For ten years, I've followed the game through its defining moments and the stories behind them, bringing readers precise reporting and the passion that makes the sport matter.

**Why one is better:**

Prompt B produces a recognizable identity because it specifies a name, publication, specialty, experience, and style. Prompt A leaves those decisions open, producing an introduction that could describe almost any reporter.

## Title Prompts

**My event:**

In a fictional newsroom practice scenario, a student uses an AI assistant to draft a Python function that calculates an average. The first draft divides by zero when given an empty list. The student adds an explicit empty-input check and reruns the empty-list test successfully. The student says, "The AI gave me a starting point, but the test told me whether it worked."

**Prompt 1 result:**

Student Fixes Error in AI-Generated Python Code

**Prompt 2 result:**

AI Wrote the Function. An Empty List Exposed the Bug.

**Prompt 3 result:**

1. AI Wrote the Function. An Empty List Exposed the Bug. — It contrasts code generation with the evidence provided by a test.
2. One Empty List, One AI-Generated Bug — It makes the technical failure concrete and concise.
3. When AI Writes Code, Tests Still Matter — It highlights the broader lesson without claiming that all generated code fails.
4. A Python Average Function Meets Its Edge Case — It identifies the exact kind of problem encountered.
5. From AI Draft to Tested Fix — It emphasizes the student's intervention and the successful retest.

**What I would change:**

I would specify a maximum headline length and identify the intended audience as beginner programmers. I would also require each headline to avoid implying that a single successful test proves the whole function is correct.

## API Prompts

**System prompt used in article.py:**

You are Yousef Haddad, a journalist specializing in AI-assisted software development and software reliability for The Amman Tech Desk, a fictional technology publication. Your writing style is precise, accessible, skeptical, and evidence-driven. Your fictional background is in software testing and technology reporting, with a focus on how developers verify AI-generated code. Explain technical ideas through concrete examples and distinguish observed facts from claims.

**User prompt used in article.py:**

In a fictional newsroom practice scenario, a student uses an AI assistant to draft a Python function that calculates an average. The first draft divides by zero when given an empty list. The student adds an explicit empty-input check and reruns the empty-list test successfully. The student says, "The AI gave me a starting point, but the test told me whether it worked."

Write a punchy, specific title and an introduction of exactly three sentences in your journalist style. Use only the supplied scenario facts; explicitly identify it as fictional practice, not real reporting. Do not invent names, dates, metrics, additional tests, or quotations. Return plain text only, with the title on its own line and blank lines between paragraphs; no Markdown, HTML, labels, or commentary.

**Result displayed in index.html:**

AI‑Assisted Average: A Student Learns to Test Before Trust

In a fictional newsroom practice scenario, a student uses an AI assistant to draft a Python function that calculates an average. The initial version divides by zero when given an empty list, but the student adds an explicit empty‑input check and reruns the test successfully. The student remarks, "The AI gave me a starting point, but the test told me whether it worked," underscoring that verification, not the AI alone, determines correctness.

**What surprised me:**

I was surprised that the same prompting techniques used in the browser could be integrated into Python to automatically generate and display an article in a web page. Unlike the browser, working through code required configuring an API connection and troubleshooting errors, but it made the process reusable and automated.

**Difference between prompts:**

The system prompt defines the journalist's persistent identity and writing rules, while the user prompt specifies the event and the requested output.

## Full Article Prompt

**Serious version prompt:**

In a fictional newsroom practice scenario, a student uses an AI assistant to draft a Python function that calculates an average. The first draft divides by zero when given an empty list. The student adds an explicit empty-input check and reruns the empty-list test successfully. The student says, "The AI gave me a starting point, but the test told me whether it worked."

Write a complete article with a specific title, an introduction of two to three sentences, three to four short body paragraphs, and a separate closing paragraph naturally introducing the supplied student quote verbatim. Use only the supplied scenario facts; explicitly identify it as fictional practice, not real reporting. Do not invent names, dates, metrics, additional tests, or quotations. Return plain text only, with the title on its own line and blank lines between paragraphs; no Markdown, HTML, labels, or commentary. Use a serious, measured journalistic tone.

**Satirical version prompt:**

In a fictional newsroom practice scenario, a student uses an AI assistant to draft a Python function that calculates an average. The first draft divides by zero when given an empty list. The student adds an explicit empty-input check and reruns the empty-list test successfully. The student says, "The AI gave me a starting point, but the test told me whether it worked."

Write a complete article with a specific title, an introduction of two to three sentences, three to four short body paragraphs, and a separate closing paragraph naturally introducing the supplied student quote verbatim. Use only the supplied scenario facts; explicitly identify it as fictional practice, not real reporting. Do not invent names, dates, metrics, additional tests, or quotations. Return plain text only, with the title on its own line and blank lines between paragraphs; no Markdown, HTML, labels, or commentary. Use dry, deadpan satire through understatement and ironic framing of the coding process. Preserve every scenario fact and the exact quotation; do not ridicule the student or invent absurd events.

**What changed between the two:**

The prompts keep the event, article structure, factual constraints, and closing quotation identical. The serious prompt requests measured reporting, while the satirical prompt requests dry understatement and irony. In practice, the second article remained largely serious, so the intended tonal contrast was not achieved.

**3 tips for a colleague:**

1. Define the journalist's specialty and style explicitly; the persona-based headline example is more distinctive than the generic headline.
2. Specify observable style requirements and check the result against them. Asking for deadpan satire alone did not produce a clearly satirical article in this run.
3. Supply exact facts and quotations, then verify each claim against the source. Both articles added an unspecified sentinel value or exception, and one successful test does not prove correctness across all input sizes.

### Actual API results

**Serious edition:**

AI‑Assisted Coding: A Classroom Experiment in Reliability

In a fictional newsroom practice scenario, a student employed an AI assistant to draft a Python function that calculates an average. The initial version of the code divided by zero when presented with an empty list, a flaw that the student promptly identified. After adding an explicit check for an empty input, the student reran the test and observed successful completion.

The AI’s output provided a functional skeleton that calculated the mean of a list of numbers. However, the absence of error handling meant that the division operation would attempt to divide by the length of the list, which is zero in the empty‑list case, leading to a runtime exception.

Recognizing the failure, the student inserted a guard clause that returned a sentinel value or raised a descriptive error when the input list was empty. This modification ensured that the function no longer performed an illegal division and that it behaved predictably across all input sizes.

The subsequent test, which supplied an empty list as input, confirmed that the revised function handled the edge case gracefully. The test’s outcome served as concrete evidence that the code now met the specified requirements, illustrating the indispensable role of testing in validating AI‑generated code.

“The AI gave me a starting point, but the test told me whether it worked.”

**Satirical edition:**

AI-Generated Code: A Lesson in Testing

In a recent classroom exercise, a student leveraged an AI assistant to generate a Python function for computing an average. The initial draft contained a flaw that caused a division-by-zero error when presented with an empty list. The student corrected the issue with a simple guard clause and verified the fix with a test.

The AI’s output was a starting point, but the code was incomplete. The function attempted to divide the sum of elements by the length of the list without checking for emptiness. This oversight is a textbook example of why automated code generation does not replace rigorous validation.

The student added an explicit check for an empty input, returning a sentinel value or raising an exception. With this guard in place, the function no longer attempted to divide by zero. Running the empty‑list test again produced the expected result, confirming the fix.

The scenario underscores the role of tests as the ultimate arbiter of correctness. Even when a language model supplies syntactically correct code, it can still produce logical errors that only a test can reveal. The iterative cycle of generate, test, and refine remains essential in software development.

In this fictional newsroom practice scenario, the student noted, "The AI gave me a starting point, but the test told me whether it worked."

### Output review and technical observations

Both API calls completed and both editions appeared in the generated page after troubleshooting an earlier blank second edition. The earlier blank response's exact cause was not confirmed by diagnostic output. The serious article has three body paragraphs and preserves the quote, but does not introduce its closing quote naturally. The satirical article also has three body paragraphs and introduces the supplied quote, but its tone is mostly conventional reporting. Both add unsupported implementation details. The serious article also claims predictable behavior across all input sizes without evidence, and the satirical introduction calls the event recent without a supplied date. A future prompt should identify the scenario as fictional in the introduction, prohibit specifying the return value or exception type, limit conclusions to the empty-list retest, and require concrete instances of deadpan irony without introducing new facts. These improvements are proposed, not tested.
