# Repository Rename Checklist

Status: **completed**. The GitHub repository was renamed from `azure-sre-agent-AmeriGas` (previous name, kept here as a historical reference) to `azure-sre-agent-ZavaGas`.

This is documentation only. Nothing in this checklist is executed by, or required for, the ZavaGas rebrand (issue #27) to be considered code-complete.

> ZavaGas and all companies, people, locations, operational data, and incidents in this lab are fictional and used only for demonstration.

## Outcome

- Current repository: `johnstel/azure-sre-agent-ZavaGas`.
- Previous repository name `johnstel/azure-sre-agent-AmeriGas` redirects to the new name.
- Application code, infrastructure, and governance policy do not depend on the GitHub repository name, so the rename required no code changes.
- Git history, branches, issues, and PRs were preserved by the rename. Nothing was rewritten or force-pushed.

## Steps taken

1. Chose the new name `azure-sre-agent-ZavaGas`.
2. Renamed via GitHub Settings → General → Repository name.
3. Updated the local `origin` remote to the new repository URL.

## Remaining follow-ups for owners

1. **Contributors** should update existing clones with `git remote set-url origin <new-url>`. The old URL keeps working through GitHub's redirect for now.
2. **Update external references** the owner controls: CI/CD systems, deploy hooks, bookmarks, wiki links, internal documentation, Copilot Space configuration, and any other tooling that hardcodes the `owner/repo` string. Do not rely on GitHub's redirect indefinitely.
3. **Do not** rewrite git history, force-push, or delete/recreate the repository to change the name again. A rename preserves all commits, branches, issues, and PRs.
4. **Do not** edit the body of already-closed issues/PRs to scrub the old brand name. Those are archival records, excluded from this rebrand's scope (see `docs/BRAND-POLICY.md`'s exclusions).
5. The local devcontainer's `.devcontainer/devcontainer.json` `name` field (`ZavaGas Propane SRE Demo Lab`) already uses the fictional brand and does not need to change.

## What does NOT require a repository rename

- Everything covered by issue #27's code scope (portals, Mission Control, IaC metadata, scripts, docs, governance policy) is already rebranded and does not depend on the GitHub repository's name.
- Azure resource names (`rg-srelab-*`, `aks-srelab`) and the Kubernetes `propane` namespace are intentionally brand-neutral and are never touched by a repository rename.
