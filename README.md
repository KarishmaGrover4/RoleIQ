# RoleIQ — Company Intelligence & Role Transformation Engine

RoleIQ is a portable agent skill for preparing candidates for a specific company, role, and interview round. It connects credible public evidence to role requirements, identifies carefully qualified business hypotheses, and helps the candidate present truthful, measurable solutions.

**Independent project:** RoleIQ is separate from PM Command Center. It is a text-based skill package, not a live company intelligence service and not an application that guarantees interview outcomes.

## What it does

- Builds a time-boxed interview brief for urgent interviews (including 1–2 day preparation).
- Separates verified facts, corroborated findings, hypotheses, and unknowns.
- Maps company evidence to the job description and likely role mandate.
- Prepares round-specific questions, including terminology/framework checks and scenario questions.
- Supports PMI/PMP concepts, Agile, Scrum, SAFe, and predictive/hybrid delivery without treating certifications as proof of competence.
- Produces a practical solution, implementation approach, risks, dependencies, and measurable KPIs.
- Maps candidate experience honestly; it never invents achievements or claims.
- Provides research request prompts for Perplexity and Grok plus source validation rules.
- Includes synthetic cases across industries and acceptance scenarios.

## Repository map

```text
roleiq/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── VERSION
├── LICENSE
├── references/
│   ├── workflow.md
│   ├── evidence-and-confidence.md
│   ├── company-and-role-diagnosis.md
│   ├── interview-rounds-and-question-bank.md
│   ├── frameworks-and-terminology.md
│   ├── solution-and-measurement.md
│   ├── candidate-truthfulness.md
│   ├── research-prompts.md
│   ├── synthetic-cases.md
│   └── output-templates.md
├── templates/
│   ├── interview-brief.md
│   └── research-request.md
└── tests/
    ├── acceptance-criteria.md
    └── scenarios.md
```

## Install

### Claude Skills

1. Download the ZIP and extract it.
2. Copy the `roleiq/` directory into the skills location supported by your Claude environment (commonly `~/.claude/skills/roleiq/` for local Claude Code use, or upload the skill folder through the Skills interface where available).
3. Keep `SKILL.md` and the `references/` directory together. The skill uses relative links to its reference files.
4. Start a conversation with the skill and provide the company, exact role/JD, interview round/date, and candidate background.

### Other compatible agents

Import `SKILL.md` as the main instruction and retain the complete `references/` folder. If the platform cannot resolve file references, paste the relevant reference modules into its knowledge/context area. Prompts for external research are in `references/research-prompts.md`.

## Typical use

Provide: company, job title, job description/link, interview date and round, location/business unit if known, candidate resume or experience summary, and available preparation time. RoleIQ asks only for missing information that materially affects the result. For urgent interviews it prioritizes a high-yield brief rather than a 30/60/90-day roadmap.

If current company-specific research is needed and browsing is unavailable, RoleIQ must say so and prepare a clearly labeled research request for Perplexity, Grok, or another research model. Never present an unverified hypothesis as a company fact or imply that an external research prompt was actually run.

## Validation and limits

This package has been checked for required files, non-empty modules, relative reference targets, and ZIP contents. Acceptance scenarios are specified in `tests/`; those scenarios describe expected behavior and have not been executed against a live LLM. No live company research, interview outcome, remote GitHub repository, or behavioral performance is claimed.

## Versioning

The package follows Semantic Versioning. See `VERSION` and `CHANGELOG.md`. Update the version and changelog for every published release. Keep changes backward-compatible within a minor version where practical.

## License

MIT. See `LICENSE`.
