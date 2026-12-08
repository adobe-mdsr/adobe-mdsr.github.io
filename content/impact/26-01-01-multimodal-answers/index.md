---
title: "Multimodal Answers in Coworker"
date: 2026-01-01

authors:
- Sohan Patnaik
- Milan Aggarwal
- Sumit Bhatia

publishDate: "2026-01-01T00:00:00Z"
---
When users ask how to configure or troubleshoot Adobe Experience Platform (AEP), written instructions are often easier to follow when they include screenshots or videos. We developed an approach that brings relevant visuals from Adobe's product documentation directly into Coworker's answers. Each visual appears next to the step it explains, so users can follow the instructions without leaving the conversation.

The challenge is finding the right visual for each question. Our approach searches image captions and video transcripts, and also examines media on documentation pages relevant to the question. It selects visuals that help explain the steps and includes them in how-to and troubleshooting answers. For simple questions, such as product definitions, it leaves them out.

## An Example

The example below is a real exchange with the AEP AI Assistant, which runs on Agent Orchestrator. A user working with Query Service encountered an error asking them to enable error diagnostics and ingest their data again. They asked how to do this.

![The AEP AI Assistant's answer to a Query Service question, with a screenshot of the Dataflow run details page and the Preview error diagnostics option highlighted](dataflow-run-details.png)

The assistant provides the documented steps and places a screenshot of the Dataflow run details page immediately after the step that refers to it. The screenshot highlights the Preview error diagnostics option, showing users exactly where to go next.

The user can see exactly where to click next without leaving the conversation. In a review of 50 questions written by internal experts, 37 answers were fully correct. The work was published at SIGIR 2026.

Learn more:

- [Enhancing Enterprise Assistant Responses with Rich Multimodal Artifacts from Product Documentation](https://dl.acm.org/doi/10.1145/3805712.3808518)
