# Reviewer Guide

Reviewers represent OSL's values during affiliation reviews. Be transparent,
kind, specific, and evidence-based.

Use [the OSL Alliance project-review skill](../.agents/skills/project-review/SKILL.md)
for evidence handling, proportional baseline checks, the R1–R12 rubric, and human
follow-up. Apply [adopted affiliation criteria](criteria.md) when they are stricter
than the skill's proposed baselines.

New applications receive a preliminary bot report. To request a fresh report on
an existing application, add `status: needs-triage`; remove and re-add it if it is
already present. The report updates in place and cannot substitute for the
skill's deeper investigation or a human decision. See
[bot setup and sampling limits](bot-workflows.md#preliminary-project-review-bot).
You can also run **Actions → Affiliation bot → Run workflow** with the issue
number. Legacy incubation applications are recognized automatically.

The author-facing report summarizes strengths and priority concerns, with a
follow-up checklist at the end. Expand **Detailed findings, evidence, and review
scope** for the full rubric, evidence, and reviewer responsibilities. An updated
evaluation also posts a short reply linking to the existing review comment.

## Reviewing relevance and significance

Before recommending Alliance membership, use the [relevance and significance criteria](criteria.md#project-relevance-and-significance) and the [project-review skill](../.agents/skills/project-review/SKILL.md) to explain **why the project is useful**, not merely whether it passes automated checks.

Write a short evidence-backed assessment of **who needs the project, what core functionality demonstrably works, how it complements or differs from relevant alternatives, and why it is maintainable and worth supporting under OSL**. If comparisons or real-world use cannot be verified, identify the uncertainty and ask a focused question rather than guessing. A smaller, newer, or stable low-activity project should not be penalized for lack of popularity.

Consider whether maintainers can meaningfully participate in Alliance collaboration. A technically compliant application may still be a poor fit when its purpose is too vague, the core functionality is unsubstantiated, maintainers cannot explain or maintain the code, or there is no credible reciprocal engagement. Explain any such concern with examples and a path to improve; do not use an opaque relevance score.

AI and bot findings help structure evidence but **must not substitute for independent human judgment**. Read the actual code, documentation, and workflow evidence as needed, and ask for domain expertise where research or safety claims exceed your knowledge.

## Review principles

- Ask for links and evidence, not only claims.
- Explain missing requirements clearly.
- Do not approve if the license or Code of Conduct is missing.
- Do not approve if maintainers are unreachable.
- Do not imply funding, GSoC participation, internships, grants, mentors,
  contributors, promotion, maintenance, certification, or endorsement.
- Make affiliation boundaries explicit.
- If unsure, mark `status: needs-info` or ask another reviewer.
- Use labels consistently.
- Leave a decision comment when approving or declining.

## Suggested completeness response

```markdown
Thanks for your request. Before OSL can continue the review, please add links or
evidence for:

- ...

After updating the issue, please leave a comment so reviewers know it is ready
for another look.
```

## Suggested approval comment

```markdown
Thanks for your request. OSL has approved this project for affiliation.

Next steps:

- Please add the OSL affiliation acknowledgement to your README/docs.
- OSL will add the project to the public project list.
- Participation in GSoC, internships, grants, or sponsorship opportunities is
  not guaranteed and depends on program availability, mentor capacity, project
  readiness, and limited slots.
- The project remains independently governed and maintained by its maintainers.
```

## Suggested declined comment

```markdown
Thanks for your request. OSL cannot approve affiliation at this time because:

- ...

You are welcome to apply again after addressing these points.
```

## Suggested at-risk maintenance comment

```markdown
OSL is reviewing this affiliated project because one or more baseline
requirements may need attention:

- ...

Please respond with updated links or context. If OSL cannot confirm the baseline
requirements after the review period, affiliation may be paused or removed from
public lists. Removal is not permanent; projects may request reactivation after
restoring the requirements.
```

## Label use

Use type, status, check, priority, decision, and bot labels as documented in
[labels.md](labels.md). Avoid conflicting status labels where possible; for
example, remove `status: needs-triage` when applying `status: in-review` or
`status: approved`.
