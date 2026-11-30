# How we check tests for unfair outcomes

**Version 0.1 (draft for review by assessment and fairness experts)**

A skills test is only useful if it measures skill, not background. Every OpenProof test is audited before it is marked `stable`, and again with every major release. Results are published in this repository.

## What we collect, and how

- **Opt-in only.** People can choose to share information such as gender, age band, country, disability and first language. Saying no never affects their test or credential.
- **Kept separate.** This information is stored apart from test answers and names, and is never shown to employers or used in matching.
- **Never part of scoring or matching.** It exists only to check whether tests treat groups fairly.
- **Lawful.** Handled in line with UK GDPR and Nigeria's Data Protection Act (NDPA).

## What we measure

For each test version and each group:

1. **Level rates.** The share of people reaching Level 3 or above.
2. **Adverse impact ratio.** Each group's Level 3+ rate divided by the rate of the group with the highest rate. A ratio below **0.8** (the widely used "four-fifths" guideline) is flagged for review.
3. **Item checks.** For each question, we compare how people with the same overall score answer it across groups. A question that people of equal ability answer very differently by group is flagged.
4. **Reviewer consistency.** For written tasks, how often reviewers agree, and whether scores differ by group for answers of similar quality.

## Privacy safeguards

- We only publish figures for groups with **at least 20 people**, so no one can be identified.
- Published results are aggregates only. No individual data leaves the system.

## What happens when something is flagged

1. A review group, including members of the talent advisory council (see [GOVERNANCE.md](../GOVERNANCE.md)), examines the flagged test or question.
2. Questions found to be unfair are rewritten or removed, and the test gets a new version.
3. The finding and the fix are published in the audit report.
4. Credentials already issued stay valid, and their holders can retake the new version free of charge.

## Limits we are honest about

- Opt-in data may not represent everyone who takes a test.
- Small groups can't be measured reliably until numbers grow.
- Statistical checks find warning signs; people still have to judge whether a difference is unfair.

We would welcome review of this method. Please open an issue.
