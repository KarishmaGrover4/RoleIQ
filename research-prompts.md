# External research request prompts

Use these prompts when the active assistant cannot browse or the user wants a separate research model to gather current evidence. The prompt requests research; it does not mean research was executed. Prefer original sources and ask for accessible URLs and dates. Paste results back into RoleIQ for validation.

## Perplexity prompt

```text
Research [COMPANY], specifically [BUSINESS UNIT/REGION if known], for interview preparation for [EXACT ROLE] using this job description: [PASTE JD OR URL]. Interview round/date: [ROUND, DATE].

Find current, specific evidence relevant to the role: business model/customers, stated priorities, product/operational changes, financial or regulatory developments, and public challenges/opportunities. Prioritize company filings, official pages/releases, earnings materials, regulator sources, then reputable independent reporting. For each item give: exact claim, source title and publisher, publication/event date, direct URL, brief supporting excerpt/paraphrase, why it matters to this JD, and limitations. Identify duplicated reporting and conflicts. Do not infer internal root causes as facts. Separate verified facts from hypotheses and unknowns. Return 5–10 strongest role-relevant signals, with at least 3 primary sources if available. Do not invent citations. If evidence is absent, say so.
```

## Grok prompt

```text
Build an evidence-led company and role research brief for [COMPANY / BUSINESS UNIT] and [EXACT ROLE]. Job description: [PASTE JD OR URL]. Interview: [ROUND, DATE].

Search the open web and, where useful, public posts from official company accounts/executives. Prioritize primary sources and reputable independent reporting. Return specific recent signals with source title, publisher/account, date, direct URL, supported claim, relevance to a stated JD duty, confidence, and caveat. Flag posts that are opinion, promotional, or unverified. Look for counterevidence and alternative explanations. Never claim that a hypothesis is a confirmed company problem. Do not fabricate links or quote private/internal information. If you cannot verify a point, mark it unknown.
```

## Validation after return

Open source URLs when possible; verify claim wording, date, original provenance, independence, and relevance. Reclassify confidence under `evidence-and-confidence.md`. Remove unsupported claims. Report research gaps and contradictions. Never rely on model-generated citations without checking the destination and content.
