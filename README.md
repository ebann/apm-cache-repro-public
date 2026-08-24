# apm-cache-repro

Minimal fixture repository for reproducing APM persistent-git-cache behaviour.

Two dependency shapes are provided:

| Path | Dependency shape |
|---|---|
| `apm.yml` (repo root) | whole-repo package `<owner>/<repo>` |
| `skills/hello-world/` | subdirectory package `<owner>/<repo>/skills/hello-world` |

Both packages are empty placeholders. The repository exists only so that the
same content can be published twice, once private and once public, making
repository visibility the single variable under test.
