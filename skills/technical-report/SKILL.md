---
name: technical-report
description: Draft or review technical proposals, assessments, reports, and implementation guides that explain a workflow and help readers make a decision. Use when the report needs evidence, requirements, tradeoffs, a worked example, or rollout criteria.
license: MIT
---

# Technical reports

Identify the audience, the decision or task, the scope, and the available evidence. Ask for missing information if it could change the recommendation. If you can proceed without it, draft with the gap labeled as an assumption or an open question. Keep the decision summary short for leads and put implementation details where engineers can find them.

## Choose the output

- Start with the [Markdown template](assets/technical-report-template.md) unless the user requests another format. Omit sections or tables that don't help the reader.
- For Word, use the [Word template](assets/technical-report-template.dotx) as the layout for a new document if the client can use it. If the client can't produce that file, deliver Markdown, point to the template, and explain what wasn't produced. Don't overwrite the starter files.

Resolve these links from the directory containing this `SKILL.md`, regardless of how the skill was installed.

## Build the report

1. **At a glance:** Lead with the outcome, recommendation, and decision or first action. Make it clear who's responsible where that is known.
2. **Problem and current workflow:** Trace one task through the systems or people that handle it today. Show the failure point and its consequence. Distinguish observed facts from assumptions and avoid inventing a baseline.
3. **Design principles:** Turn broad goals into requirements a reader can check. For each, say what must happen and what evidence would show it works.
4. **Recommendation and tradeoffs:** Explain how the recommendation meets the requirements, what it costs or leaves unresolved, and when you'd choose a credible alternative. Add a system or sequence diagram only if it answers a reader's question, such as where data crosses a boundary or who approves a change. Use a readable format the client supports, including a text flow if needed. Label the important steps, add a caption, and keep editable source when possible.
5. **Worked example:** Follow one task from trigger and input through the checks, handoffs, and result. Show what a person verifies or what happens on failure if it matters. Label illustrative examples as such.
6. **Next decisions and measures:** Give each material action or decision an owner where known, the first step, and an exit criterion or evidence to collect. Call out the uncertainties that could change the plan.
7. **References:** Link material claims directly to the supporting source or use numbered citations with destination URLs. Prefer primary evidence for observed behavior and official documentation for product capabilities. Never invent a citation, result, or measurement.

Before sharing, check the recommendation against the evidence, verify links and metrics, check that figures are readable at the intended size, and surface unresolved assumptions. Remove bracketed cues, unused placeholders, and drafting notes. If you export a file, check the rendered pages and contents links when the client can do so.
