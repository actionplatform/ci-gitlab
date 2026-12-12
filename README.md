# ci-gitlab

GitLab CI job templates for check, release, publish and git-flow, included, not copied.

## Use

```yaml
include:
  - remote: https://raw.githubusercontent.com/actionplatform/ci-gitlab/v1/ci.yml

image: python:3.14
stages: [test, deploy]

check:
  extends: .ap-check
```
