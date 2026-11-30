# OpenProof role test format

**Version 0.1 (draft for community review)**

This document describes how an OpenProof role test is structured, delivered and scored. The machine-readable version is [`role-test.schema.json`](role-test.schema.json). A complete example is [`tests/customer-support-specialist.json`](../tests/customer-support-specialist.json).

## Design goals

- **Show what people can do, not what they claim.** Questions are built around realistic work situations, not trivia.
- **Hard to game.** Timed tests, item pools and randomised order mean two people rarely see the same test.
- **Open to inspection.** Every question, answer key and rubric is public. We accept that people can study the bank: if someone learns every scenario well, they have learned the job.
- **Fair and accessible.** Plain English, short texts, no cultural trivia, and delivery that works on WhatsApp and slow connections.

## Structure

A role test has four parts.

### 1. Metadata

| Field | Meaning |
|---|---|
| `id` | Short, unique, lowercase identifier, for example `customer-support-specialist` |
| `version` | Semantic version. Any change to items or scoring creates a new version |
| `title` | Human-readable role name |
| `status` | `draft`, `pilot` or `stable` |
| `skills` | The skills this test measures, each with an `id` and a plain description |
| `licence` | Content licence, normally `CC-BY-4.0` |

### 2. Delivery rules

| Field | Meaning |
|---|---|
| `time_limit_minutes` | Total time allowed |
| `channels` | Where the test can be taken: `web`, `whatsapp` |
| `randomise_item_order` | Shuffle the order of questions |
| `randomise_option_order` | Shuffle answer options |
| `accommodations` | Supported adjustments, such as extra time |

### 3. Sections and item pools

A test is split into **sections**. Each section has a **pool** of items and a `draw` number: the number of items picked at random from the pool for each attempt. Pools should hold at least 1.5 times the `draw` number.

There are two item types.

**Multiple choice (`mcq`)**: a short work scenario, three or four options, one correct answer, a fixed number of points, the skill it measures and a `rationale` explaining the answer. The rationale is published, so people learn from the test.

**Written task (`written`)**: a realistic task, such as replying to a customer. It is scored against a **rubric** of criteria, each worth 0 to 4 points with a description of each score. Written tasks are always scored by people (see Scoring).

### 4. Scoring and levels

- Multiple-choice items are scored automatically.
- Written tasks are scored by **two trained reviewers** using the rubric. If their scores differ by more than one point on any criterion, a third reviewer decides.
- The final score is a percentage of the maximum points available.
- The percentage maps to **five levels**:

| Level | Name | Meaning |
|---|---|---|
| 1 | Foundation | Knows the basics; needs close guidance |
| 2 | Developing | Handles routine work with some support |
| 3 | Proficient | Works independently on most tasks |
| 4 | Advanced | Handles complex situations and guides others |
| 5 | Expert | Sets standards and solves new problems |

Each test sets its own percentage thresholds for each level, and publishes them.

## Retakes

People can retake a test after a waiting period set in the test file (default 30 days). They see a fresh random draw.

## Versioning and review

- Every change to items, answer keys or thresholds creates a new version.
- Credentials record the exact test version, so a level always means what it meant at the time.
- A test moves from `draft` to `pilot` after community review, and from `pilot` to `stable` after a published bias audit (see [docs/bias-audit.md](../docs/bias-audit.md)).
