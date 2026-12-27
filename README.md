# .github

This repository contains the MavFi Foundation GitHub organization profile
and is intended to hold shared GitHub community files and templates as they
are established.

Organization-wide development and contribution guidance is being developed
in [mff-docs-public](https://github.com/MavFi-Foundation/mff-docs-public).

## Issue types

[Issue types reference](ISSUE_TYPES.md) provides an overview and links to
authoritative documentation on the work-item types used across the organization.

## Labels

[Labels reference](LABELS.md) documents the starting set of labels recommended
for all repositories and guidance on effective labeling practices.

## Copilot instructions

[Copilot instructions](.github/copilot-instructions.md) are the source for
shared public guidance for implementation and review. Supported Copilot
features can use them in this repository; other repositories do not
automatically inherit them.

### Keeping repositories current

1. Review and merge changes to the shared instructions here first. The
   default branch is the published baseline; uncommitted changes are not
   available to other repositories.
2. In each applicable repository, copy the complete shared instruction file
   verbatim into `.github/copilot-instructions.md`, between the markers
   `<!-- BEGIN shared public instructions -->` and
   `<!-- END shared public instructions -->`. Put repository-specific
   instructions outside that block. Record the source commit ID outside the
   block so maintainers can identify the baseline without changing its text.
3. When the source changes, compare each repository's block with the current
   source and submit a reviewed pull request for each required update. Preserve
   project-specific instructions and check for conflicts. Until an update is
   merged, the repository's default branch remains on its previous version.
   Repeat the comparison periodically and before important reviews; an old
   commit ID or an unavailable source is not proof the instructions are current.
4. When repository templates are established, include the same public block
   and source commit ID in them, and update the templates through review too.
   A template copies files only when a repository is created; it does not
   synchronize existing repositories. Review a new repository's copy against
   the latest source.

This is a manual process until a synchronization tool is explicitly set up.
An approved script or GitHub Actions workflow could later propose update
pull requests, but must preserve repository-specific guidance and require
review. A link to shared guidance alone does not ensure that an agent reads it.

For each intended client and review surface, verify that custom instructions
are enabled and actually included. Ask the agent to read applicable supporting
guidance when necessary and report inaccessible or outdated sources. Review
outputs and check the GitHub
[support matrix](https://docs.github.com/en/copilot/reference/custom-instructions-support);
discovery does not guarantee that instructions were followed.

### Organization settings

An organization owner can review and copy the public instructions into
[organization custom instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-organization-instructions)
for supported GitHub experiences, subject to the organization's plan. This
is optional and does not replace repository copies for unsupported clients;
keep configured settings current when the source changes.

Instructions assist review; they do not enforce policy, provide access to
other repositories, or replace human review.