# .github

The AraWrite organization's public profile, in [`profile/README.md`](profile/README.md),
and the workflows several repos run alike.

## Shared workflows

Each is a [reusable workflow](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
on `workflow_call`, with no inputs, outputs or secrets.
Its job runs in the calling repo, on that repo's self-hosted runners.
This repo runs no workflow of its own.

| File | What its job checks | Caller's permissions |
|---|---|---|
| [`secret-scan.yml`](.github/workflows/secret-scan.yml) | gitleaks finds no secret in the pushed or proposed commits | `contents: read` |
| [`pr-checklist.yml`](.github/workflows/pr-checklist.yml) | a ready PR's body has no unchecked box outside "Left to do" and code blocks | `{}` |
| [`main-from-dev.yml`](.github/workflows/main-from-dev.yml) | a PR into `main` comes from `dev` | `contents: read` |

## Calling one

A repo keeps its own workflow file, with its own `name`, `on` and `permissions`,
and one job whose id is the shared job's, calling the shared file by a tag's full commit SHA:

```yaml
jobs:
  secret-scan:
    uses: arawrite/.github/.github/workflows/secret-scan.yml@<full SHA> # v1.0.2
```

The check is then named `<job> / <job>`, such as `secret-scan / secret-scan`.
A shared job can only narrow the caller's permissions.
Dependabot's `github-actions` updates move the pin to each new tag
once the tag is three days old, the default cooldown of the
[Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference),
at the repo's next weekly run;
a repo without Dependabot moves it by hand.

## Releasing a change

Each change merges into `main` and is tagged there with the next
[Semantic Versioning](https://semver.org/) version, such as `v1.0.2`.
This repo has no Dependabot, so the `actions/checkout` pin moves by hand, with a new tag.
