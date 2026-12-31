---
title: "Recipes"
weight: 65
description: "Complete configurations for common repositories: a monorepo, an existing codebase, an open-source library, a documentation repository, a company."
---

# Recipes

Each recipe is a complete `.fleetlint.yaml` with the commands around it. Start from the one closest to your repository; [configuration](configuration.md) explains every key.

## Which one fits

| Your repository | Preset | Tier | Start with |
|---|---|---|---|
| an experiment or a script | `minimal` | 3 | [only the essentials](#only-the-essentials) |
| existing code with many findings | `recommended` | 2 | [an existing codebase](#an-existing-codebase) |
| several projects, several teams | `recommended` | 2, or per folder | [a monorepo](#a-monorepo-with-folders-owned-by-teams) |
| a public library | `oss` | 1 | [an open-source library](#an-open-source-library) |
| documentation or configuration, no code | `recommended` | 2 | [a documentation repository](#a-documentation-repository) |
| one of many in a company | your own catalog | set centrally | [a company](#a-company) |

## Only the essentials

```sh
fleetlint init --preset minimal
```

```yaml
version: 1
extends: [fleetlint:minimal]
facts: { tier: 3 }
```

`minimal` has 8 rules no repository should fail: nothing secret, accidental or oversized is tracked, and there are no conflict markers. From tier 2 it asks for git hooks with a secret scan, and in a public repository for a license. Change the preset to `recommended` when others start to rely on the repository.

## An existing codebase

The goal is a check that is green today and fails on anything that gets worse.

1. Write the configuration and look at the findings:

   ```sh
   fleetlint init --tier 2
   fleetlint
   ```

2. Commit it, then take the files that can be written. Read the diff and run `make check` (or your task runner's `check`) before you commit; a `note:` in the output names what is left to do by hand, such as updating a lockfile.

   ```sh
   git add .fleetlint.yaml && git commit -m "chore: add fleetlint"
   fleetlint fix --apply
   ```

3. Record what is left, and commit the file. From now on only new findings fail:

   ```sh
   fleetlint baseline
   git add .fleetlint-baseline.json
   ```

4. Fix the recorded findings a few at a time, errors first. `fleetlint check --format agent` writes them as a task list for a coding agent. Run `fleetlint baseline` again after each round: it removes what is fixed and never adds anything.

A finding you have decided to live with is an exception with a reason and an end, not a baseline entry:

```yaml
version: 1
extends: [fleetlint:recommended]
facts: { tier: 2 }
exceptions:
  - rule: repo/dev-environment
    reason: "the build needs licensed hardware; no container can run it"
    until: 2027-12-31
```

## A monorepo with folders owned by teams

The platform team owns the root file, each team the file in its folder.

```yaml
version: 1
extends: [fleetlint:recommended]
facts: { tier: 2 }
```

In `services/billing/.fleetlint.yaml`, the file of the team that runs it in production:

```yaml
version: 1
facts: { tier: 1 }
overrides:
  quality/mutation-gate: { severity: warning }
```

- `fleetlint init` in the folder writes that file with what was detected there. The file makes the folder a subproject; the root file does not have to list it.
- A folder's file sets `tier`, `stacks` and `taskrunner`, `overrides` and `exceptions`. The catalogs, and facts such as the visibility, belong to the root file, so every team works from the same rules.
- A setting has one place: set the tier of a folder in its own file or under `scopes:` in the root file, not in both.
- `fleetlint` in the folder shows that folder only, with the results a run at the root has for it. CI runs it at the root, once.
- Put `/.fleetlint.yaml` into `CODEOWNERS` for the platform team, and `/services/billing/` for the billing team.

A few folders with one owner need no files of their own:

```yaml
version: 1
extends: [fleetlint:recommended]
facts: { tier: 2 }
scopes:
  - { path: ., stacks: [go] }
  - { path: web, stacks: [node] }
  - { path: tools/prototype, stacks: [python], facts: { tier: 3 } }
```

The list replaces detection. `check` notes a subproject it leaves out.

## An open-source library

```yaml
version: 1
extends: [fleetlint:oss]
facts: { tier: 1 }
overrides:
  release/api-compatibility: { severity: error }
```

`oss` is `recommended` with the rules for public repositories switched on, whatever the forge says: license, security policy, contribution guide. You can use it before the repository is published. Tier 1 adds the release rules: what a release publishes is signed, has an SBOM and provenance, and comes from a trusted publisher where the registry offers one. The override turns a breaking change of the public API into an error.

`fleetlint:strict` goes further: every warning is an error. Move to it once `recommended` is clean, not before.

## A documentation repository

```yaml
version: 1
extends: [fleetlint:recommended]
facts: { tier: 2 }
```

Without code there is nothing to compile, test or measure. fleetlint asks for a `check` target, hooks and a check workflow, and leaves out tests, coverage, a changelog and a development environment. `fix --apply` writes a short task runner file to match. A Hugo site is a stack of its own, see [Hugo](stacks.md#hugo--static-sites).

## Infrastructure next to an application

```yaml
version: 1
extends: [fleetlint:recommended]
facts: { tier: 2 }
```

Terraform, Helm and Ansible are [stacks](stacks.md) like any language, so no configuration is needed: `infra/` with a `.terraform.lock.hcl` and `deploy/` with a `Chart.yaml` are found and checked as projects of their own. The task runner file `fix --apply` writes at the root runs the commands of all of them. A Terraform folder that is only a module, without a lock file or a backend, belongs to the project around it; list it under `scopes:` to have it checked by itself.

## A company

One repository holds the standards, every other one extends it:

<!-- example: unchecked, git.example.com does not exist -->
```yaml
version: 1
extends:
  - fleetlint:recommended
  - git+https://git.example.com/acme/standards.git//catalog.yaml@0123456789abcdef0123456789abcdef01234567
```

Roll it out in steps, each only when the one before is quiet:

1. **Look.** `fleetlint fleet --from github:acme` writes one report on all repositories. Nothing changes in them.
2. **Onboard.** Run the action or the GitLab component with `pr: true`: each repository gets a pull request with its configuration, and is not gated before that is merged.
3. **Warn.** Keep `fail-on: error`, and let the catalog raise only what everyone agrees on.
4. **Hold.** Lock the few rules that are not up for debate, and give the others a severity floor. Teams can still make reasoned, expiring exceptions.

[Organisations](organisations.md) has each step in full.

## Good practice

- **Choose the tier by what the repository is, not by what it passes.** Tier 3 for something you may throw away, 2 for something you use, 1 for what others depend on. Raise it when that changes.
- **Start with `recommended` and a baseline** instead of a long list of disabled rules. A baseline shrinks by itself; an `enabled: false` stays.
- **Give every exception a reason and an `until`.** An exception that has no end is a decision, so write it as an override with a reason.
- **Tighten one step at a time:** `fail-on: error`, then `fail-on: warning`, then `strict`.
- **Pin what CI runs.** Pin the action or the component, and let Renovate raise it, so that a new rule arrives in a pull request and not in someone's unrelated build.
- **Say it once.** What holds for every repository belongs in the shared catalog, what holds for a repository in its root file, what holds for a folder in the folder's file.
