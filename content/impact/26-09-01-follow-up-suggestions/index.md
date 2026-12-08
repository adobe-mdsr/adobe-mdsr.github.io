---
title: "Follow-up Suggestions"
date: 2026-09-01

authors:
- Kowndinya Renduchintala
- Sohan Patnaik
- Milan Aggarwal
- Sumit Bhatia

publishDate: "2026-09-01T00:00:00Z"
---
Users often need help exploring a product beyond their initial question, but may not know what to ask next. Coworker's Product Knowledge skill addresses this by suggesting four relevant follow-up questions below each answer. Users can select a suggestion to continue the conversation without having to formulate another question. For example, a user who asks "sms" might be prompted with "How can I configure SMS messaging in Adobe Journey Optimizer?"

The challenge is to suggest questions that genuinely help users explore a product, rather than simply rephrasing their original query. We developed a method that identifies related topics in Adobe's product documentation, including information not covered in the initial answer. The suggestions are designed to be answerable from available documentation, avoid repeating the original question, and reflect the user's language and level of experience.

A key part of this work is learning which topics naturally follow one another. Traditional similarity-based retrieval finds related content but does not capture the relationships between topics or the order in which users might explore them. Instead of relying on expensive LLM calls at query time, we mined naturally occurring pairs of passages from product documentation and trained a model to predict which passage should come first. This model ranks candidate follow-up suggestions based on how naturally one topic leads to another.

**Impact:** The approach improved follow-up suggestion quality by 12 percentage points in evaluations by LLM judges.
