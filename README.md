# Juno PM, by BusyVCWorks

> Turns scattered Jira product intake into evidence-backed clarification, historical insights and accountable human decisions.

_AI Product Management Certification · December 2026 · v2.4.0_

This repo is my final project for the **AI Product Management Certification**. Each module's artifact lives in its own folder.

**How to use this template:** click **Use this template → Create a new repository**, name it `juno-pm`, and commit one module's artifact per session. In Module 6, the **Final Project Deliverables Builder** reads these files and turns them into your final presentation.

---

## Module artifacts

### M1 · Save a Prompt as a Reusable Skill
- **Skill file**, [`01-prompting/skill-file.md`](01-prompting/skill-file.md)

### M2 · Prototype the Idea Worth Building
- **Prototype**, [`02-prototype/prototype.md`](02-prototype/prototype.md). [Interactive intake workspace](02-prototype/juno-demo.html) and [evaluation lab](02-prototype/eval-lab.html).

### M3 · Write an AI PRD Engineers Can Build from
- **AI PRD**, [`03-harness-prd/prd.md`](03-harness-prd/prd.md)

### M4 · Decide When an Agent Acts on Its Own
- **Agent plan, control panel settings, and test cases**, [`04-agentic-workflows/agent-control-panel.md`](04-agentic-workflows/agent-control-panel.md). From the two Module 4 labs.

### M5 · Write the Rubric That Scores AI Output
- **Human eval rubric**, [`05-evals/human-rubric.md`](05-evals/human-rubric.md). From the Module 5 lab. Additional: [golden dataset](05-evals/golden-dataset.md) and [evaluation results](05-evals/evaluation-results.md).

### M6 · Prove the AI Feature Is Worth Keeping
- **Final presentation**, `final-presentation.html`. Built in the **Final Project Deliverables Builder** from the files above, then committed here. Submit this repo's URL and the presentation (the file, or its GitHub Pages link) on the Learning Platform.

---

## Repo structure

```
juno-pm/
├── README.md                          ← this overview
├── final-presentation.html            ← M6: final presentation, from the builder
├── 01-prompting/
│   └── skill-file.md                  ← M1: Juno's skill file (Role/Task/Constraints/Format)
├── 02-prototype/
│   ├── prototype.md                   ← M2: prototype link + what it demonstrates\n│   ├── juno-demo.html                 ← interactive intake simulation\n│   └── eval-lab.html                  ← original evaluation lab
├── 03-harness-prd/
│   └── prd.md                         ← M3: AI PRD specifying all six harness surfaces
├── 04-agentic-workflows/
│   └── agent-control-panel.md         ← M4: agent plan and test cases
└── 05-evals/
    ├── human-rubric.md                ← M5: human eval rubric
    ├── golden-dataset.md              ← controlled synthetic cases
    └── evaluation-results.md          ← provisional evaluation evidence
```

---

**Scope:** certification prototype with prior controlled Jira test evidence. Production controls are specifications, not deployed infrastructure. No autonomous Juno review scheduler is active. Deployment details must be configured privately; no real customer data or credentials belong here. Current evaluation is a tabletop exercise, pending independent human calibration and runtime fault injection.

_Certification submission, AI Product Management Certification._
