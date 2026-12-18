# VeriFast - Community Health Files

This repository contains the
default [community health files](https://help.github.com/en/github/building-a-strong-community/creating-a-default-community-health-file)
for the [`VeriFast`](https://github.com/rentify-admin) organization, and the workflows and actions our repositories
share.

## Publishing packages to JFrog

Our apps install private Composer and npm packages from the [Verifast JFrog registry](https://verifast.jfrog.io).
[`publish-jfrog.yml`](.github/workflows/publish-jfrog.yml) uploads a package's tagged version there, so pushing the tag
is the whole release.

Each package repository calls it from `.github/workflows/publish-jfrog.yml`:

```yaml
name: Publish to JFrog

on:
  push:
    tags: ["*"]

jobs:
  publish:
    permissions:
      contents: read
      id-token: write
    uses: rentify-admin/.github/.github/workflows/publish-jfrog.yml@master
    with:
      type: composer # or npm, with build-script and node-version as needed
```

- The job logs in to JFrog with the run's GitHub OIDC token; no JFrog credential is stored in GitHub.
- JFrog lets only tag runs of this workflow, from `master`, upload. Every other workflow in the organization can read
  the registry but not write to it.
- A published version can't be replaced. Re-running a tag that's already published from the same commit succeeds
  without uploading; a tag that points at a different commit fails. Tag a new version instead.
- Composer packages are uploaded as `git archive` of the tag, so `export-ignore` in `.gitattributes` applies. The
  version comes from the tag; a `version` in `composer.json` must match it.
- npm packages are installed, built with `build-script` (if set) and packed; `package.json`'s `version` must match
  the tag, with or without a leading `v`.

## Installing packages from JFrog in CI

Packages install their sibling packages from JFrog, not from GitHub. Their
`composer.json` lists our JFrog Composer registry instead of GitHub `vcs`
repositories:

```json
"repositories": [
    {
        "type": "composer",
        "url": "https://verifast.jfrog.io/artifactory/api/composer/verifast-composer"
    },
    {
        "packagist.org": false
    }
]
```

In CI, the `setup-jfrog` action logs Composer in to JFrog with the job's GitHub
OIDC token, so no credential is stored in the repository. Run it before
`composer install`, in a job that grants `id-token: write`:

```yaml
-   name: Log in to JFrog
    uses: rentify-admin/.github/.github/actions/setup-jfrog@master
```

On your own machine, log in once with a JFrog identity token:

```bash
composer config --global bearer.verifast.jfrog.io <token>
```
