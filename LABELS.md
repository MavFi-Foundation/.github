# Labels

The MavFi Foundation uses labels to add flexible context to tracked work,
complementing issue types and Projects. Labels help with filtering, organization,
and visibility without duplicating issue type or Project status.

## Starting label set

The following labels are recommended as org-level defaults for new repositories.
Start with only the labels your project actually uses.

| Label | Use it for |
| --- | --- |
| `needs-info` | More context is needed before a decision or investigation |
| `needs-investigation` | The cause or nature of the report is not yet understood |
| `good first issue` | Scoped and documented as a potential entry point for a newer contributor |
| `help wanted` | Maintainers welcome outside help on this work |
| `area: documentation` | The work relates primarily to documentation |

## Guidance

For comprehensive guidance on labeling strategy, triaging incoming work, and
deciding when to add project-specific labels, see
[mff-docs-public: Triage and labels](https://github.com/MavFi-Foundation/mff-docs-public/blob/main/process/triage-and-labels.md).

Key principles:
- Remove triage labels (`needs-info`, `needs-investigation`) when they no longer apply
- Add area labels only where they help filtering; use consistent names across a project
- Avoid duplicating issue type or Project status in labels unless there is a specific benefit
- If priority is needed, prefer one clearly defined source of truth, such as a Project field
- Labels do not replace issue descriptions or decisions

## Adding labels over time

This is a minimal starting set. As your projects mature and you identify patterns
in your work, you can add new labels iteratively. Document them in this file or
in your project's contributing guidance when they become stable.
