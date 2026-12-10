---
title: "Extended Mode"
date: 2026-11-01

authors:
- Milan Aggarwal
- Sumit Bhatia

publishDate: "2026-11-01T00:00:00Z"
---
Not every question needs the same level of effort. A quick factual question may need a direct answer, while a complex task benefits from additional checks. Extended Mode lets Coworker users choose when to spend more time on an answer.

When enabled, Coworker first generates an answer, then reviews it against the user's request and the skill's guidelines, correcting errors and filling gaps before presenting the final response. Users can also inspect the original draft to see what changed.

## How It Works

The main challenge was making this review process work across all Coworker skills, which are developed by different teams. We integrated it directly into the Coworker platform, allowing it to review responses across skills without requiring changes to individual skill instructions.

To keep the process transparent, the original draft is retained as a collapsed note rather than displayed as a second answer. If the review fails, Coworker falls back to the original draft instead of returning an empty response.

## Impact

- **Improved answer quality**: Extended Mode improved answer quality by 24% on a Product Knowledge benchmark, with a 76% increase in response latency. On Operational Insights questions, it also made substantially more corrections than regressions.
- **Real-world adoption**: Launched in July 2026, Extended Mode was being used by 60 organizations by the end of August, primarily for analytical and complex tasks.
- **Helped complete unfinished work**: In a sample of 80 conversations using both modes, approximately 90% used Extended Mode to continue or complete work started in the default mode. Examples included completing a cancelled audience build with the required policy and regulatory exclusions, and creating all 12 requested Workfront tasks after the default mode had failed.
- **Catches technical errors**: The review process also identifies issues such as incorrect SQL syntax and invalid API endpoints before presenting the final answer.

Extended Mode is optional and can be configured or disabled for individual environments without redeploying the platform.
