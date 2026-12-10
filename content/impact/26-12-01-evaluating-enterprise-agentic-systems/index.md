---
title: "Evaluating Enterprise Agentic Systems"
date: 2026-12-01

authors:
- Karan Gupta
- Aditya Basu
- Sumit Bhatia
- Nikaash Puri

publishDate: "2026-12-01T00:00:00Z"
---
Enterprise AI agents decide what information to retrieve, which tools to use, and how to complete a task. Their decisions can vary even when users ask the same question. In enterprise settings, where mistakes can be costly, evaluating an agent on a single run is not enough. Traditional test sets cover only anticipated scenarios, while task-completion scores and LLM-based evaluations can miss inconsistencies in how agents carry out tasks. At MDSR, we are developing evaluation methods to measure this variability and uncover failures across realistic user interactions.

## Measuring consistency across runs

We evaluated a deployed enterprise documentation assistant across repeated runs and found that the correct documentation page appeared in at least one run for 69.4% of questions, but in every run for only 50.9%. This gap reveals how a single successful run can mask inconsistent agent behaviour. Analysis of execution traces showed that retrieval planning was the largest source of variation. Our findings highlight the need to evaluate agents across repeated runs and examine both retrieval and answer quality rather than relying on a single score.

## Testing agent skills automatically

We are also developing Evals Studio, a framework that tests enterprise agent skills without requiring manually written test cases or reference answers. Given a skill description, it generates user profiles, realistic workflows, and conversations designed to expose likely failure modes, such as ambiguous requests, out-of-scope questions, and changes in important details.

Instead of comparing responses against fixed answers, Evals Studio checks whether the agent behaves as expected. For example, rephrasing a question should preserve its meaning, while changing an important detail, such as a date range, should change the answer. An LLM evaluator assesses the responses and identifies where the skill succeeds or fails.

## Making evaluation accessible

We have packaged Evals Studio as a plugin that lets skill owners evaluate their own skills through Coworker. It generates test conversations, runs them through the actual agent environment, and produces reports highlighting areas for improvement. Test execution uses Coworker's own platform and tools rather than an external execution service.

Learn more:

- [Agentic Systems Need Multi-Run Evaluation](https://arxiv.org/abs/2611.31266)
