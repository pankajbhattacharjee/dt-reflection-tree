# The Daily Reflection Tree

A deterministic end-of-day reflection agent designed for the DT Fellowship assignment.

## What this project contains

```text
/tree/reflection-tree.json       Main deterministic reflection tree data
/tree/tree-diagram.md            Mermaid diagram of the branching structure
/agent/app.py                    Python CLI agent that loads and walks the tree
/transcripts/persona-1-transcript.md
/transcripts/persona-2-transcript.md
write-up.md                      Design rationale
README.md                        Project guide
```

## Core constraint

The product does not call any LLM at runtime. The intelligence is encoded in the tree structure, option signals, deterministic decision rules, and text interpolation.

## Requirements covered

- 25+ total nodes
- 8+ question nodes with fixed options
- 4+ decision nodes
- 4+ reflection nodes
- 2+ bridge nodes
- All three axes in order:
  1. Locus: Victim vs Victor
  2. Orientation: Contribution vs Entitlement
  3. Radius: Self-Centrism vs Altrocentrism
- Summary node with interpolated path data
- Optional bonus CLI agent
- Two sample transcripts

## How to run

From the project root:

```bash
python agent/app.py
```

The agent loads `tree/reflection-tree.json`, asks fixed-option questions, records signals, branches deterministically, and produces a final reflection summary.

## Data format

Each node has an `id`, `type`, `text`, and routing information. Question options may include:

```json
{
  "label": "Find one thing I could control",
  "signal": "axis1:internal",
  "target": "A1_Q2_CHOICE"
}
```

Signals update simple tallies such as:

```text
axis1.internal += 1
axis2.contribution += 1
axis3.other += 1
```

Decision nodes route based on previous answers or dominant tallies. No scoring model or machine learning is used.
