# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings of this repo's issue tracker, `panopticorp-ai/AI-WORKSPACE`. The labels are that repository's, not `linkendr/gods-eye-view`'s. Every gods-eye-view issue also carries `project:gods-eye-view`.

| Label in mattpocock/skills | Label in our tracker | Meaning                                  |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | Requires human implementation            |
| `wontfix`                  | `wontfix`            | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), use the corresponding label string from this table.

Edit the right-hand column to match whatever vocabulary you actually use.

## Lane labels

Each `ready-for-agent` issue of a product repository carries one lane label (these three exist in `panopticorp-ai/AI-WORKSPACE`) (Kendrick, 2026-11-20, linkendr/tools#672). The lane says which build coordinator owns it. A lane groups tickets that touch different files, so its workers run side by side. It is not a code layer: a feature's API route, data and page stay one ticket in one lane.

| Label | Takes |
|---|---|
| `lane:sources` | One connector, data pull or source record for one external publisher per ticket |
| `lane:product` | A user-facing feature: its route, mart and page together |
| `lane:platform` | CI, scheduled jobs, logging, deploy, rollback and other repository tooling |

- Whoever marks an issue `ready-for-agent` adds its lane label. A spec or parent issue gets none.
- A project may add a lane in its `AGENTS.md`, named `lane:<name>` with `<name>` in `[a-z0-9-]+`.
- No lane label, or more than one, puts the issue in the project's `main` lane.
- The coordinator counts lanes and never relabels to move work. Rule owner: `~/Workspace/docs/agents/triage-labels.md#lane-labels`.
