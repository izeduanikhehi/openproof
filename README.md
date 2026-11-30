# OpenProof

**Open, talent-owned skills verification for Africa and the UK.**

Proof of skill should belong to the worker, not the platform. OpenProof gives anyone a free, portable and bias-audited way to show what they can do.

> Status: early draft, open for community review. Nothing here is final, and we want your input.

---

## The problem

Across Africa and the UK, people are hired on who they know and how polished their CV looks, not on what they can do.

Hiring costs are rising, skills gaps aren't closing, and CVs are easier than ever to polish. Proof of skill has become the only signal employers can trust. Yet the tools that test skills today are mostly closed, expensive and owned by vendors. The results sit inside one platform, and the person who earned them cannot take them anywhere else.

The people who lose out first are those without networks: early-career, self-taught and career-changing talent.

## What OpenProof is

OpenProof is an open-source toolkit with three parts.

| Part | What it does |
|---|---|
| **Open role tests** | A public library of timed, randomised role tests. Each test places a person on one of five transparent levels, with its scoring rules published in full. |
| **Skills assistant** | A chat assistant, usable on WhatsApp and low-bandwidth web, that turns an employer's problem ("our sign-ups drop off at onboarding") into the skills worth testing. |
| **Portable credentials** | Credentials built on the [Open Badges 3.0](https://www.imsglobal.org/spec/ob/v3p0) and [W3C Verifiable Credentials](https://www.w3.org/TR/vc-data-model-2.0/) standards. Talent keep them and can share them with any employer, job board or training provider. |

Every release comes with a **public bias audit** of pass rates across groups.

## Principles

1. **Talent own their proof.** Credentials belong to the person who earned them, not to us or to any employer.
2. **Tests are open.** Every question bank, timing rule and scoring rubric is public, so anyone can inspect, challenge and improve it.
3. **Fairness is measured in public.** We publish pass rates across groups and act when a test treats people unfairly.
4. **Humans make the decisions.** The assistant recommends. People review written answers, and employers decide who to hire.
5. **Built for low bandwidth.** Everything should work on a basic smartphone, on WhatsApp, on patchy data.
6. **Free at the core.** Anyone can run OpenProof without paying anyone, including us.

## What's in this repository

| File | What it is |
|---|---|
| [test-format.md](test-format.md) | How an OpenProof role test is structured |
| [role-test.schema.json](role-test.schema.json) | Machine-readable format for role tests (JSON Schema) |
| [customer-support-specialist.json](customer-support-specialist.json) | Sample role test (draft) |
| [example-credential.json](example-credential.json) | Sample Open Badges 3.0 credential |
| [bias-audit.md](bias-audit.md) | How we check tests for unfair outcomes |
| [roadmap.md](roadmap.md) | 12-month plan |
| [GOVERNANCE.md](GOVERNANCE.md) | How decisions are made |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to help |
| [LICENSING.md](LICENSING.md) | What licences apply |
| [index.html](index.html) | Project website, live at [izeduanikhehi.github.io/openproof](https://izeduanikhehi.github.io/openproof/) |

## Where this comes from

OpenProof grows out of [HireFoster](https://hirefoster.com), a skills-first hiring service whose team has recruited 400+ people (including temporary roles) for 50+ startups in the UK and Africa. HireFoster places talent on five levels through role tests and matches them to employers through chat. 82% of its recruiters came back.

OpenProof takes the parts of that approach that should be public infrastructure and makes them open. HireFoster will be one organisation using OpenProof among many. Nobody needs HireFoster to use OpenProof.

## Get involved

We are looking for:

- **Talent** willing to try draft tests and tell us what felt unfair or unclear
- **Small employers, bootcamps and NGOs** in Nigeria, other African markets and the UK who would use open tests
- **Engineers** interested in verifiable credentials, WhatsApp bots and assessment tooling
- **Assessment and fairness experts** to review our bias-audit method

Open an issue in this repository, or email **ized@thezedi.co.uk**.

## Maintainer

**Ized Uanikhehi**, co-founder of HireFoster. 17 years in digital strategy and communications, including CNN's Africa Bureau. [LinkedIn](https://www.linkedin.com/in/izeduanikhehi)

## Licence

Code is licensed under Apache 2.0. Tests, documentation and other content are licensed under CC BY 4.0. See [LICENSING.md](LICENSING.md).
