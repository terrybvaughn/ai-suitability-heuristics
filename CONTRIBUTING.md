# Contributing

This framework is a living reference. If you've identified a task pattern that makes work well-suited for AI, or you see ways to improve an existing heuristic, contributions are welcome.

## Types of Contributions

**Propose a new heuristic**
You've observed a pattern in tasks that makes them good candidates for AI, and it doesn't fit any existing heuristic.

**Refine an existing heuristic**
An existing heuristic needs a clearer definition, additional patterns or better examples.

**Improve documentation**
The README, templates or contributing guidelines could be clearer or more helpful.

## What Makes a Good Heuristic

A heuristic identifies observable characteristics of the task itself, not characteristics of potential solutions. Good heuristics:

**Describe task patterns, not implementation patterns**
Focus on what makes the work challenging or time-consuming, not on how AI might solve it. For example, "Natural Language Dialog" describes tasks where conversational information exchange is more efficient than structured input. It doesn't prescribe building a chatbot.

**Are role-agnostic**
The heuristic applies across different industries and job functions. Avoid framing heuristics around specific roles like marketers, developers or executives. The framework is for anyone who works.

**Sit upstream of implementation**
Don't drift into architecture decisions, RAG patterns, model selection or workflow engineering. The framework helps identify opportunities before you decide how to build.

**Identify patterns that are distinct**
The heuristic captures something that isn't already covered by existing heuristics. Some overlap is fine, but the pattern should be recognizable as distinct.

**Include observable patterns**
List specific characteristics that help readers identify when the heuristic applies to their work. Patterns should be concrete enough to recognize in practice.

## Document Structure

Each heuristic follows the template in `templates/heuristic.md`:

```markdown
---
category: [Cognition | Execution | Interaction]
heuristic: [Heuristic Name]
---

# [Heuristic Name]

[One or two sentence definition of the heuristic]

## Patterns
Observable characteristics that suggest this heuristic is present:

* [Pattern description]
* [Pattern description]
* [Pattern description]

## Examples

* **[Example type]**: [Example description]
* **[Example type]**: [Example description]
* **[Example type]**: [Example description]
```

**Definition**: One or two sentences that capture the core pattern. Be direct and specific.

**Patterns**: Observable characteristics that help readers recognize when the heuristic applies. Each pattern should be a single, distinct characteristic. List 5-7 patterns.

**Examples**: Generic, relatable examples that illustrate the heuristic across different contexts. Aim for 5 examples. Keep them brief (one sentence each).

## Writing Guidelines

**Keep examples generic and relatable**
Examples should work across industries and roles. Avoid examples that only make sense to specialists or require domain knowledge to understand.

**Focus on task characteristics**
Describe what makes the task challenging or time-consuming, not what AI could do about it. Stay problem-focused, not solution-focused.

**Use direct language**
Avoid inflated phrases, unnecessary adverbs and vague descriptions. If something takes significant time, say so. If domain expertise is required, say so.

**Make patterns atomic**
Each pattern should describe one observable characteristic. Don't combine multiple patterns into a single bullet point.

## How to Submit

1. **Open an issue first** if you're proposing a new heuristic or significant changes to an existing one. This lets us discuss the approach before you invest time in writing.
2. **Fork the repository** and create a new branch for your changes.
3. **Make your changes** following the structure and guidelines above.
4. **Submit a pull request** with a clear description of what you're proposing and why.

## Questions?

If you're unsure whether a pattern qualifies as a heuristic, or you need clarification on the guidelines, open an issue. We're happy to discuss.