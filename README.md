# PSC - DevOps Templates

> Part of **[Nubo Native Platform (NNP)](https://github.com/orgs/Nubo-Native-Platform/repositories)** ·
> Area: **Platform Setup & Configuration (PSC)** · License: **Apache-2.0**

**Centralized, reusable CI templates** for the Nubo Native Platform. Every repo
gets the same build pipeline by calling one of these shared workflows — fix or
improve the pipeline **once here**, and all repos pick it up.

> 🛠️ **Scope: build stage only** (compile + test). Deployment is intentionally
> **not** included yet.

## Available reusable workflows
| Stack | Workflow | Does |
|-------|----------|------|
| Java / Maven | [`.github/workflows/maven-build.yml`](.github/workflows/maven-build.yml) | JDK setup, cache, `mvn clean verify` (build + test); resolves shared NNP artifacts from GitHub Packages |
| Node | [`.github/workflows/node-build.yml`](.github/workflows/node-build.yml) | Node setup, `npm ci`, `npm run lint`/`build` (if present) |
| Go | [`.github/workflows/go-build.yml`](.github/workflows/go-build.yml) | Go setup, `go vet` / `build` / `test` |

## How to use it (in any NNP repo)

Add **one** file, `.github/workflows/build.yml`, that *calls* the shared
workflow. Full copy-paste examples are in [`examples/`](examples):

### Java / Maven
```yaml
name: Build
on:
  push: { branches: [main] }
  pull_request:
jobs:
  build:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/maven-build.yml@main
    with:
      java-version: "17"
      working-directory: "."                       # e.g. "nnp-portal-backend"
      settings-path: ".mvn/settings.xml.example"   # for GitHub Packages parent POM
```

### Node
```yaml
jobs:
  build:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/node-build.yml@main
    with:
      node-version: "20"
      working-directory: "."
```

### Go
```yaml
jobs:
  build:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/go-build.yml@main
    with:
      go-version: "1.22"
      working-directory: "."
```

## Inputs
| Workflow | Input | Default | Notes |
|----------|-------|---------|-------|
| maven | `java-version` | `17` | JDK version |
| maven | `working-directory` | `.` | module dir (use for nested modules) |
| maven | `settings-path` | `""` | optional `settings.xml` (GitHub Packages) |
| node | `node-version` | `20` | |
| node | `working-directory` | `.` | dir with `package.json` |
| go | `go-version` | `1.22` | |
| go | `working-directory` | `.` | dir with `go.mod` |

## Notes
- **Pinning:** `@main` always uses the latest template. To lock a version, tag a
  release here and call `...@v1`.
- **Permissions:** the Maven/Node workflows request `packages: read` so builds
  can pull shared NNP artifacts from GitHub Packages using the repo's own
  `GITHUB_TOKEN` — no personal tokens needed in CI.
- **Deployment** (container build/publish, environment rollout) will be added as
  separate reusable workflows when the project moves past the build stage.

## Community & contributing
- 🤝 [Contributing guide](CONTRIBUTING.md) · 📜 [Code of Conduct](CODE_OF_CONDUCT.md)
- 🔐 [Security policy](SECURITY.md) · 👥 [Maintainers](MAINTAINERS.md)

Contact: **contribution@nubons.com**

## License
Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).
