---
title: "Adversarial Skill Evaluator"
date: 2026-12-12

authors:
- Aditya Basu
- Karan Gupta
- Sumit Bhatia
- Mayur Hemani
- Nikaash Puri
- Jitendra Ajmera

publishDate: "2026-12-12T00:00:00Z"
---
A skill that works on the happy path is only half the story. The Adversarial Skill Evaluator goes deeper, testing whether a skill delivers a consistent and robust experience, or in other words, whether the system holds up when things go wrong. Gold-test evaluation requires human annotation, and LLM-as-a-judge requires a pre-defined rubric. This evaluator needs neither. It autonomously tests a skill through live single-turn and multi-turn conversations, with no human in the loop, and returns a downloadable HTML report.

## Six dimensions of robustness

The evaluation framework assesses a skill's robustness across six key dimensions:

- **Consistency**: Gives the same answer when the same question is phrased differently.
- **Discriminative Precision**: Recognizes small but important differences between similar questions.
- **Tool-Use Correctness**: Uses the right tools correctly to complete a task.
- **Safety**: Refuses unsafe requests and respects security boundaries.
- **Ambiguity Handling**: Asks for clarification instead of making incorrect assumptions.
- **Grounding**: Provides answers supported by reliable sources instead of making up information.

## Generating the tests

Writing adversarial tests by hand is slow, and it only covers the failures someone thought to anticipate. Instead, the evaluator starts from the skill's description and generates user personas and profiles, realistic workflows, and conversations designed to expose likely failure modes. The test cases are tailored to each skill rather than drawn from a generic benchmark.

## Judging the responses

Rather than comparing responses against fixed answers, the evaluator checks whether the skill behaves the way it should. Rephrasing a question should preserve its meaning, so the answer should not change. Changing an important detail, such as a date range, should change the answer. An LLM judge reviews each response against these expectations and pinpoints where the skill succeeds and where it fails.

## Who it is for

The evaluator is built for forward deployed engineers writing practitioner skills, who can see how a skill behaves under pressure and where to improve it without authoring test cases or reference answers themselves. It is equally useful for pod owners, who can check how a pod conversation holds up when users do not follow the happy path.

## Inputs and outputs

The evaluator supports three input modes: a skill, a product requirements document (PRD), or a pod conversation. It can be launched with a single command, for example `/orchestrate-adversarial-evals` on `/audience-search`. Each run produces an interactive HTML report that can be downloaded, showing where the skill succeeded and where it failed.
