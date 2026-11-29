<p align="center">
  <img src="https://raw.githubusercontent.com/actionplatform/action-platform/master/docs/assets/icon.svg" alt="Action Platform" width="120">
</p>

<h1 align="center">ci-gitlab</h1>

<p align="center">
  <strong>GitLab CI job templates for check, release, publish and git-flow — included, not copied.</strong>
</p>

<p align="center">
  <a href="https://github.com/actionplatform/ci-gitlab/releases"><img alt="release" src="https://img.shields.io/github/v/release/actionplatform/ci-gitlab?style=flat-square&logo=github&label=release&color=2ea44f"></a>
  <a href="https://github.com/actionplatform/ci-gitlab/actions/workflows/test.yml"><img alt="test" src="https://img.shields.io/github/actions/workflow/status/actionplatform/ci-gitlab/test.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=test"></a>
</p>

---

Every GitLab project copies the same `.gitlab-ci.yml`: setup, lint, tests, commit and branch checks, a release job on tags. **ci-gitlab** is that file as five job templates you `extends`. The logic lives in [ci-scripts](https://github.com/actionplatform/ci-scripts), fetched at `v1`; fix it once, move the tag, and every project picks it up.

## Quickstart

```yaml
include:
  - remote: https://raw.githubusercontent.com/actionplatform/ci-gitlab/v1/ci.yml

image: python:3.14
stages: [test, deploy]

check:
  extends: .ap-check
conventional-commit:
  extends: .ap-conventional-commit
gitflow:
  extends: .ap-gitflow
release:
  extends: .ap-release
```

## What you get

| Template | Does |
|----------|------|
| `.ap-check` | setup + lint + format + tests |
| `.ap-conventional-commit` | Conventional Commits on merge requests |
| `.ap-gitflow` | branch name and merge target follow git-flow |
| `.ap-release` | version bump on `vX.Y.Z` tags (needs `CI_PUSH_TOKEN`) |
| `.ap-publish` | build + publish a library for the registry, on a pipeline run with `AP_VERSION` and `AP_REGISTRY` |

Set `AP_SCRIPTS` to point every job at another ci-scripts archive.

## Images per language

Pick the `image:` for your language; each one runs setup and check in the `Test` workflow of this repository.

| Language | Image |
|----------|-------|
| `python` | `python:3.14` |
| `node` | `node:26` |
| `go` | `golang:1.27` |
| `php` | `composer:2` (its PHP, 8.5 today) or `php:<version>-cli` for a newer version pinned in `.php-version` / composer.json (setup installs Composer, git and unzip) |
| `java` | `maven:3-eclipse-temurin-25`; Gradle builds `gradle:9-jdk25` |
| `kotlin` | `gradle:9-jdk25`; Maven builds `maven:3-eclipse-temurin-25` |
| `rust` | `rust:1` |
| `ruby` | `ruby:4.0` |
| `csharp` | `mcr.microsoft.com/dotnet/sdk:10.0` |
| `elixir` | `elixir:1.20` |
| `swift` | `swift:6.4` (no curl; the templates install it when missing) |
| `scala` | `sbtscala/scala-sbt:eclipse-temurin-25.0.5_8_1.13.1_3.10.1` |

## Publish

`.ap-publish` runs ci-scripts `publish.sh`. PyPI uses trusted publishing through the job's `PYPI_ID_TOKEN` (`aud: pypi`) unless `PYPI_TOKEN` is set; other registries read their CI/CD variable: `NODE_AUTH_TOKEN`, `CARGO_REGISTRY_TOKEN`, `GEM_HOST_API_KEY`, `NUGET_API_KEY`, `HEX_API_KEY`, the sbt-ci-release `SONATYPE_*` / `PGP_*`, or the build's own Maven / Gradle settings. Swift has no registry; go and php need no upload.

```yaml
publish:
  extends: .ap-publish
```

## Check names the platform requires

The platform requires the checks `gitflow` and `conventional-commit` on merge requests into `main`, `master` and `develop`, so name the jobs exactly that.

## How it fits in Action Platform

[Action Platform](https://github.com/actionplatform/action-platform) generates projects from [templates](https://github.com/actionplatform/templates); with `ci = "gitlab"` their `.gitlab-ci.yml` is built on these templates. The platform requires the two checks above on merge requests. Siblings for other CI systems share the same [ci-scripts](https://github.com/actionplatform/ci-scripts): [ci-github](https://github.com/actionplatform/ci-github), [ci-bitbucket](https://github.com/actionplatform/ci-bitbucket), [ci-jenkins](https://github.com/actionplatform/ci-jenkins).

Tag `vX.Y.Z`; `v1` floats to the latest.

## Contributing

Read [CONTRIBUTING.md](https://github.com/actionplatform/action-platform/blob/master/CONTRIBUTING.md) in the main repository first — git-flow branches, Conventional Commits, one pull request per change. Vulnerabilities go through [SECURITY.md](https://github.com/actionplatform/action-platform/blob/master/SECURITY.md), never through a public issue.
