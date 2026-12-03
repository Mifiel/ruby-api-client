---
releasing_schema: 1
repo: Mifiel/ruby-api-client
default_branch: main
owners: ["@genaromadrid"]
packages:
  - id: api-client
    name: mifiel
    path: "."
    registry: rubygems
    registry_url: https://rubygems.org
    visibility: public
    version_files:
      - path: lib/mifiel/version.rb
        const: "Mifiel::VERSION"
    changelog:
      path: CHANGELOG.md
      format: keep-a-changelog
    tag:
      pattern: "v{version}"
      annotated: true
      signed: true
release_tool:
  name: manual
  mode: pr-only
  commands:
    prepare: []
    verify:
      - ["gem", "build", "mifiel.gemspec"]
      - ["bundle", "exec", "rspec"]
publish:
  mode: ci-trusted-publishing
  workflow: .github/workflows/publish.yml
  trigger: tag
  environment: release
secrets: []
bot:
  registry_credentials: none
---

# Releasing mifiel

Pip, Mifiel's release-preparer bot, opens the release PR. This repo has no release-please workflow or config, and no workflow creates tags.

## Steps

1. Squash-merge the release PR.
2. On the merge commit, a maintainer runs:

```sh
git tag -s vX.Y.Z -m "mifiel X.Y.Z" && git push origin vX.Y.Z
```

The organization tag ruleset restricts who can create, move, or delete `v*` tags. It does not verify tag signatures, and the publish workflow does not check them. Signing release tags with `git tag -s` is a process step. The publish workflow checks a `vMAJOR.MINOR.PATCH` tag (`v[0-9]+.[0-9]+.[0-9]+`), that it matches `Mifiel::VERSION`, and that the tagged commit is an ancestor of the default branch.

3. Approve the `release` environment deployment.
4. Confirm the version on RubyGems.

No GitHub Release.

Never delete or move a pushed tag.

## Secrets and 2FA

- No RubyGems API token anywhere: not in repository, organization, or environment secrets.
- RubyGems MFA stays required. The gemspec sets `rubygems_mfa_required`.
- The RubyGems trusted publisher is owner `Mifiel`, repo `ruby-api-client`, workflow `publish.yml`, environment `release`.

## Missing tag

RubyGems `mifiel` 2.1.0 was published on 2026-10-11 and the signed tag `v2.1.0` is missing. Genaro-only follow-up: after confirming the published gem matches a rebuild, push a signed tag on commit `a69bffe` (`bump v2.1.0`). Do not create that tag from a workflow.
