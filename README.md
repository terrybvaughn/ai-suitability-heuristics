# AI Suitability Heuristics

A practical framework for identifying which tasks are good candidates for AI automation or augmentation.

## Why This Exists

Most companies moving fast to implement AI lack a consistent way to assess whether a given task is a good candidate for it. Some tasks have characteristics that make them well-suited for AI. Others don't. This framework helps you spot the difference before you commit to a solution.

This is a problem-first approach. It sits upstream of implementation decisions like architecture, tooling or model selection. The goal is to identify task patterns that suggest AI is likely to provide the best solution.

## About This Framework

A set of eight heuristics that describe observable characteristics of work. The heuristics are role-agnostic. They apply regardless of what kind of work you do. Each heuristic captures a pattern in the task itself, not in how you might solve it.

The more heuristics a task exhibits, the stronger its case for AI.

## The Heuristics

### Cognition

**[Interpretation](heuristics/cognition/interpretation.md)**:
The volume or messiness of information makes it impractical to process manually, or the person lacks the domain knowledge or analytical skills to extract meaningful insights.

**[Anomaly Detection](heuristics/cognition/anomaly-detection.md)**:
The task requires constant vigilance to catch deviations from expected patterns, but things go wrong in the gaps between human attention or through lapses in perception.

**[Decision-Making](heuristics/cognition/decision-making.md)**:
Judgment calls require applying domain expertise to reason through the specific situation, draw inferences or evaluate trade-offs. The person either lacks that expertise or lacks the time or resources to make the decision.

### Execution

**[Automating Repetitive Work](heuristics/execution/automating-repetitive-work.md)**:
A well-defined task that gets done frequently, and the cost is human time rather than judgment.

**[Composition](heuristics/execution/composition.md)**:
The task produces text-based output: natural language, programming code, markup languages or structured data formats. The person either lacks the time or subject matter knowledge to create the composition.

**[Visual Asset Generation](heuristics/execution/visual-asset-generation.md)**:
Visual assets for communication or entertainment take time, skills and tools to produce.

### Interaction

**[Natural Language Dialog](heuristics/interaction/natural-language-dialog.md)**:
The exchange of information through conversation rather than through structured input, where natural language interaction is more efficient than forms or structured data entry.

**[Personalization](heuristics/interaction/personalization.md)**:
Output becomes more valuable when it reflects the specific context, history or role of the person receiving it.

## How to Use This Framework

Before you decide on a solution, understand the task to be done. Use these heuristics to identify the task patterns that are good candidates for AI.

A task that exhibits multiple heuristics is a stronger candidate than one that exhibits only one. The heuristics stack.

## Repository Structure

```
/
├── README.md               # This file
├── CONTRIBUTING.md         # How to propose additions or changes
├── heuristics/
│   ├── cognition/
│   │   ├── interpretation.md
│   │   ├── anomaly-detection.md
│   │   └── decision-making.md
│   ├── execution/
│   │   ├── automating-repetitive-work.md
│   │   ├── composition.md
│   │   └── visual-asset-generation.md
│   └── interaction/
│       ├── natural-language-dialog.md
│       └── personalization.md
└── templates/heuristic.md
```

Each heuristic document includes:
- A definition of the heuristic
- Observable patterns that suggest the heuristic is present
- Examples of tasks that exhibit the heuristic

## Contributing

These heuristics are a starting point, not a complete taxonomy. If you've found a pattern that isn't on this list, or you think an existing heuristic needs refinement, contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose changes.
