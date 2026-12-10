---
title: "Agentic Retrieval for Coworker Product Knowledge"
date: 2026-02-01

authors:
- Kowndinya Renduchintala
- Sohan Patnaik
- Milan Aggarwal
- Sumit Bhatia

publishDate: "2026-02-01T00:00:00Z"
---
Coworker, Adobe's AI teammate for enterprise marketing, answers product questions about Adobe Experience Platform (AEP) and the applications built on it through its Product Knowledge skill. Enterprise teams rely on these answers for configuration and troubleshooting, so the information needs to be accurate and well supported.

Our analysis of AEP AI Assistant traffic showed that about one in five answers was flagged as low confidence because of insufficient evidence. In more than half of these cases, the required information was already in Adobe's documentation but was not retrieved. Simply retrieving more pages did not help. Broader searches introduced irrelevant information and pushed response times beyond the product's limits. We developed new retrieval methods to find the right information while keeping answers relevant, grounded, and fast.

## How It Works

- **Broader retrieval with relevance filtering**: The skill first retrieves a larger set of documentation pages than a standard search. An LLM then evaluates each page in parallel and keeps only those relevant to the question.
- **Targeted follow-up searches**: Some questions cover multiple topics or products. The skill breaks these into smaller searches and checks whether each part has been answered. If information is missing, it runs one more targeted search to fill the gap. The number of searches is capped to keep response times predictable.
- **Hypothetical answers**: Users often describe problems differently from how they appear in product documentation. For complex questions, the skill generates a short passage using the language of Adobe documentation and searches with it alongside the original question. This helps retrieve information that a standard search might miss.
- **Grounded answers and clarification**: The skill searches Adobe's official documentation and uses Adobe-owned websites as a fallback. When a question could mean different things across products, it asks the user for clarification if needed.

## Impact

- **More accurate answers**: On production questions, the proportion of correct claims increased by about 6 percentage points. Grounded claims increased by about 3 percentage points.
- **Better retrieval**: Retrieval hit rate improved by 8–12 percentage points across two benchmarks. Hypothetical answers provided a further 5% improvement.
- **Fewer incorrect assumptions**: Clarifying questions improved response quality by 13.33% by helping the assistant understand what users actually meant.
- **Reliable answers in production**: Responses include references to the supporting documentation. When the information is not available, the skill acknowledges this rather than guessing. The retrieval improvements are deployed in the AEP AI Assistant and operate within its response-time limits.

Learn more:

- [CX Enterprise Coworker](https://business.adobe.com/products/cx-enterprise-coworker.html)
- [Adobe Experience Platform Agent Orchestrator](https://experienceleague.adobe.com/en/docs/cx-enterprise-ai/experience-cloud-ai/agents/agent-orchestrator)
