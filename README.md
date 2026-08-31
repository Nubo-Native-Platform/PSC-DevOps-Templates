# PSC - DevOps Templates

> Part of **[Nubo Native Platform (NNP)](https://github.com/orgs/Nubo-Native-Platform/repositories)** ·
> Area: **Platform Setup & Configuration (PSC)** · License: **Apache-2.0**

**Centralized, reusable CI templates** for the Nubo Native Platform. Every repo
gets the same build pipeline by calling one shared workflow — fix or improve a
pipeline **once here** and all repos pick it up.

> 🛠️ **Scope: build stage only** (compile / lint / test, or image build).
> Deployment is intentionally **not** included yet.

## Supported stacks
| Stack | Reusable workflow | What it runs |
|-------|-------------------|--------------|
| Java / Maven | `maven-build.yml` | `mvn clean verify` (+ GitHub Packages for shared NNP artifacts) |
| Java / Gradle | `gradle-build.yml` | `gradle build` |
| Node | `node-build.yml` | `npm ci` + lint + build |
| Python | `python-build.yml` | pip install + ruff + pytest |
| Go | `go-build.yml` | `go vet` / `build` / `test` |
| .NET | `dotnet-build.yml` | `dotnet restore` / `build` / `test` |
| Rust | `rust-build.yml` | `cargo clippy` / `build` / `test` |
| PHP | `php-build.yml` | `composer install` + phpunit |
| Ruby | `ruby-build.yml` | `bundle install` + rake/rspec |
| Docker | `docker-build.yml` | builds the image (no push) |

All live in [`.github/workflows/`](.github/workflows). Copy-paste callers are in
[`examples/`](examples).

---

## How to use it

### 1. The one-line pattern
In **your** repo, add a single file `.github/workflows/build.yml` that *calls*
the shared workflow for your stack:

```yaml
name: Build
on:
  push: { branches: [main] }
  pull_request:
jobs:
  build:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/<STACK>-build.yml@main
    with:
      <inputs>
```

Replace `<STACK>` (e.g. `maven`, `node`, `python`) and set the inputs. That's the
whole pipeline — nothing else to copy.

### 2. The easy way (GitHub UI)
In your repo go to **Actions → New workflow → "By Nubo-Native-Platform"** and
pick **NNP Maven / Node / Python / … Build**. GitHub commits the caller file for
you (these come from the org `.github` repo's workflow templates).

### 3. Per-stack examples

**Java / Maven**
```yaml
jobs:
  build:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/maven-build.yml@main
    with:
      java-version: "17"
      working-directory: "."                       # e.g. "nnp-portal-backend"
      settings-path: ".mvn/settings.xml.example"   # for the GitHub Packages parent POM
```
**Java / Gradle**
```yaml
    uses: .../gradle-build.yml@main
    with: { java-version: "17", working-directory: "." }
```
**Node**
```yaml
    uses: .../node-build.yml@main
    with: { node-version: "20", working-directory: "." }
```
**Python**
```yaml
    uses: .../python-build.yml@main
    with: { python-version: "3.12", working-directory: "." }
```
**Go**
```yaml
    uses: .../go-build.yml@main
    with: { go-version: "1.22", working-directory: "." }
```
**.NET**
```yaml
    uses: .../dotnet-build.yml@main
    with: { dotnet-version: "8.0.x", working-directory: "." }
```
**Rust**
```yaml
    uses: .../rust-build.yml@main
    with: { toolchain: "stable", working-directory: "." }
```
**PHP**
```yaml
    uses: .../php-build.yml@main
    with: { php-version: "8.3", working-directory: "." }
```
**Ruby**
```yaml
    uses: .../ruby-build.yml@main
    with: { ruby-version: "3.3", working-directory: "." }
```
**Docker (build only)**
```yaml
    uses: .../docker-build.yml@main
    with: { context: ".", dockerfile: "Dockerfile", image-name: "app" }
```

---

## Inputs reference
| Workflow | Inputs (default) |
|----------|------------------|
| maven | `java-version` (17), `working-directory` (.), `settings-path` ("") |
| gradle | `java-version` (17), `working-directory` (.) |
| node | `node-version` (20), `working-directory` (.) |
| python | `python-version` (3.12), `working-directory` (.) |
| go | `go-version` (1.22), `working-directory` (.) |
| dotnet | `dotnet-version` (8.0.x), `working-directory` (.) |
| rust | `toolchain` (stable), `working-directory` (.) |
| php | `php-version` (8.3), `working-directory` (.) |
| ruby | `ruby-version` (3.3), `working-directory` (.) |
| docker | `context` (.), `dockerfile` (Dockerfile), `image-name` (app), `platforms` (linux/amd64) |

---

## Security & supply-chain workflows

Centralized security scanning — results land in each repo's **Security** tab.

| Concern | Reusable workflow | What it does |
|---------|-------------------|--------------|
| SAST | `codeql.yml` | CodeQL static analysis (input: `languages` JSON array) |
| Dependencies (PR gate) | `dependency-review.yml` | fails PRs adding vulnerable deps |
| Vulnerabilities / misconfig | `trivy-scan.yml` | Trivy filesystem scan → SARIF |
| Secrets | `secret-scan.yml` | Gitleaks scan of code + history |
| Supply-chain posture | `scorecard.yml` | OpenSSF Scorecard → SARIF |
| SBOM | `sbom.yml` | Syft SPDX software bill of materials |

### Drop-in: one security workflow
Copy [`examples/security.yml`](examples/security.yml) to
`.github/workflows/security.yml`. It runs CodeQL + dependency review + Trivy +
secret scan on push, PR, and weekly:
```yaml
name: Security
on:
  push: { branches: [main] }
  pull_request:
  schedule: [{ cron: "0 3 * * 1" }]
jobs:
  codeql:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/codeql.yml@main
    with: { languages: '["javascript-typescript"]' }   # set to your stack
  dependency-review:
    if: github.event_name == 'pull_request'
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/dependency-review.yml@main
  trivy:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/trivy-scan.yml@main
  secret-scan:
    uses: Nubo-Native-Platform/PSC-DevOps-Templates/.github/workflows/secret-scan.yml@main
```
CodeQL `languages` values: `java-kotlin`, `javascript-typescript`, `python`,
`go`, `csharp`, `rust`, `ruby`, `c-cpp`, `swift`.

### Automated dependency updates (Dependabot)
Copy [`examples/dependabot.yml`](examples/dependabot.yml) to
`.github/dependabot.yml` and uncomment the ecosystems your repo uses
(github-actions, maven, npm, pip, gomod, cargo, nuget, composer, bundler,
docker). Dependabot then opens update PRs — which the security workflows above
automatically scan.

### Also recommended (already enabled org-wide)
- **Secret scanning + push protection** — turned on for every repo; blocks a
  push that contains a secret before it lands.

---

## Notes
- **Versioning:** `@main` tracks the latest template. To lock a version, tag a
  release here (e.g. `v1`) and call `...@v1`.
- **No secrets in CI:** the JVM/Node workflows use the repo's own `GITHUB_TOKEN`
  with `packages: read` to pull shared NNP artifacts from GitHub Packages — no
  personal tokens required.
- **Nested modules / monorepos:** set `working-directory` to the module folder.
- **Deployment** (image publish, environment rollout) will arrive later as
  separate reusable workflows — same one-line call pattern.

## Community & contributing
- 🤝 [Contributing guide](CONTRIBUTING.md) · 📜 [Code of Conduct](CODE_OF_CONDUCT.md)
- 🔐 [Security policy](SECURITY.md) · 👥 [Maintainers](MAINTAINERS.md)

Contact: **contribution@nubons.com**

## License
Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).
