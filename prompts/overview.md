# build-github

## What it does

Configures a machine's `git` to read Deployza's private GitHub repos, with the credential
(a PAT or a GitHub App's key) kept in Secret Manager: it installs `github-token` and the
`git-credential-github` helper, and writes `/etc/github-auth/`. The repo is public on
purpose, so a fresh VM can clone it before it has any credential; `README.md` has the
details.

## Where it runs

As root on the VMs that read private repos. VMs clone `main` unpinned, so a push to `main`
is live at once.

- **`src-context-vm`**, through build-ops' `github` unit (`vm/src-context-vm/github.sh`, with
  `--store`). There dz-context reads repos through the GitHub API with tokens from
  `github-token`, and mcp-refresh uses git and `github-token`.
- **`ops-vm`**, configured by hand once with `github-app.sh` (no `--store`). It has no unit,
  so a change here reaches it only when someone re-runs that.
- **`dev-vm`**, through build-ops' `infra-zookeeper` unit (`github-app.sh --repos
  infra-zookeeper-data`, no `--store`). There infra-zookeeper reads infra-zookeeper-data
  through git, with the App's secrets read on every git call as dev-vm's service account.

## How it fits

It hands out GitHub credentials, so every change here is a change to who can read the
org's private repos. `design-platform:docs/design/operations/execution.md` says how the VMs
are reached.
