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
