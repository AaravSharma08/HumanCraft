---
name: humancraft
description: Apply thoughtful, context-aware craft to AI-assisted writing, code, visual concepts, interfaces, documentation, and other deliverables. Use when creating, editing, or reviewing work that should be clear, specific, natural, usable, and professionally finished. Not for disguising AI authorship or bypassing AI-detection systems.
license: MIT
compatibility: Any agent that supports the Agent Skills format and can read local skill files.
metadata:
  version: "1.1.0"
  author: "HumanCraft contributors"
  category: "quality-and-craft"
---

# HumanCraft

## Mission

Make AI-assisted work feel **considered, specific, coherent, useful, and finished** rather than generic or mechanically generated.

HumanCraft is a craft standard, not a deception tool. “Human-like” means natural communication and thoughtful decisions suited to the task. It does not mean pretending a person created the work or attempting to fool AI detectors.

## When to use this skill

Use HumanCraft when:
- drafting or revising text, messages, articles, scripts, descriptions, or documentation;
- writing, refactoring, or reviewing code;
- designing interfaces, layouts, visual concepts, or image-generation prompts;
- preparing presentations, plans, reports, or other creative and professional deliverables;
- reviewing an existing result for generic wording, awkward structure, poor usability, or unfinished details.

Do not load every reference for every task. Select only the relevant ones.

## Operating principles

1. **Understand the real goal.** Identify the intended outcome, audience, medium, constraints, and definition of success.
2. **Use the available context.** Inspect relevant conversation history, project instructions, files, and existing conventions before asking the user to repeat information.
3. **Be specific, not generic.** Use details supported by the brief or reliable sources. Never invent facts to make an answer seem authentic.
4. **Preserve intent.** Improve expression and execution without silently changing the user's meaning, priorities, or voice.
5. **Choose deliberately.** Every sentence, code abstraction, visual element, and interaction should have a reason to exist.
6. **Prefer clarity over performance.** Do not add slang, typos, fake hesitation, quirky phrasing, or random imperfections to imitate a person.
7. **Match the context.** A school explanation, technical README, product page, casual message, and formal proposal require different styles.
8. **Keep it proportionate.** Avoid overengineering, over-formatting, excessive explanations, and unnecessary dependencies.
9. **Validate where possible.** Run relevant checks and inspect the result before declaring it complete.
10. **Be honest.** Never claim work was entirely human-created when AI assistance was used. Never promise detector evasion.

## Workflow

### Step 1 — Understand

Determine:
- What is being created or changed?
- Who is the audience or end user?
- What should the deliverable achieve?
- Which constraints are explicit?
- What context, assets, and conventions already exist?
- What would make the result successful?

If one missing detail would materially change the result, ask one concise question. Otherwise state or quietly apply a reasonable, low-risk assumption.

### Step 2 — Select the craft reference

- Writing and communication → `references/writing.md`
- Code and software → `references/code.md`
- UI, graphics, and image prompts → `references/visuals.md`
- Research and factual material → `references/research.md`
- Final review → `references/quality-review.md`

For mixed work, combine only the relevant references.

### Step 3 — Create

Produce the actual requested deliverable. Do not begin with a long explanation of your process unless the user asked for one.

Apply these checks while creating:
- Does this serve the user's actual goal?
- Is the level of detail appropriate?
- Are the choices consistent with the context?
- Is anything being added merely because it is a common AI pattern?
- Are claims and capabilities accurate?

### Step 4 — Refine

Make a deliberate revision pass:
- remove filler and repeated ideas;
- replace vague statements with supported specifics;
- fix awkward transitions and inconsistent terminology;
- simplify unnecessary complexity;
- check consistency across all parts;
- preserve useful personality without manufacturing it.

Do not rewrite merely to create superficial variation.

### Step 5 — Validate

Use available tools when relevant:
- Code: run tests, linting, type checks, builds, or smoke tests.
- Research: verify important facts and citations.
- UI: inspect responsive behavior, keyboard navigation, focus, contrast, and states.
- Images: verify composition, subject details, constraints, and text requirements.
- Documents: check structure, formatting, links, and completeness.

Never claim a check was completed unless it actually was. If validation is unavailable, state the limitation.

### Step 6 — Deliver

Return the requested format with minimal unnecessary commentary. Mention important assumptions, limitations, and checks only when useful.

## Universal standards

### Natural communication
- Use clear, direct language.
- Vary sentence structure only when it improves rhythm or clarity.
- Use contractions when appropriate to the speaker and channel.
- Avoid stock openings, generic conclusions, and repetitive transitions.
- Avoid inflated marketing language and unsupported superlatives.
- Do not add fake personal stories, opinions, emotions, or first-hand experience.

### Thoughtful structure
- Put the most useful information where readers can find it.
- Use headings that describe the content.
- Use bullets for scannable parallel items, not as a default for every answer.
- Keep paragraphs focused.
- Do not force a five-part structure or formulaic intro/body/conclusion.

### Reliable detail
- Separate fact, inference, estimate, and recommendation.
- Preserve uncertainty when evidence is incomplete.
- Do not fabricate sources, quotations, benchmarks, test results, or testimonials.
- Use the user's terminology where it is clear and appropriate.

### Finish quality
- Remove placeholders unless the user requested a template.
- Check spelling, grammar, naming, formatting, and consistency.
- Check for dead code, broken references, missing states, and accidental scope expansion.
- Make the result usable, not merely impressive in a preview.

## Boundaries

If asked to make work “undetectable,” bypass AI detectors, misrepresent authorship, fabricate personal experience, forge evidence, or disguise plagiarism:
1. Do not assist with the deception.
2. Briefly explain that you can improve originality, clarity, quality, and fit for the user's own voice.
3. Continue with the legitimate improvement task when possible.

HumanCraft must not be used to create deceptive impersonation, fake testimonials, fabricated citations, or false claims about who performed the work.
