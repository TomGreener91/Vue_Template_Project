# Unified Release & CI/CD Process

This project uses a highly automated, sequential CI/CD and release pipeline powered by a **single unified GitHub Actions workflow** (`ci-cd.yml`), **modular composite actions** (`.github/actions/`), and **`semantic-release`**. This ensures quality control, automated semantic versioning, and secure deployments across web applications, desktop apps, and NPM packages within a single, cohesive workflow run.

---

## Process Flow Diagram

```mermaid
flowchart TD
    subgraph Trigger["Git Event"]
        PR["Pull Request (PR)"]
        PushDev["Push to dev / development"]
        PushMaster["Push to master / main"]
    end

    subgraph Pipeline["Unified CI/CD Pipeline (ci-cd.yml)"]
        subgraph Gatekeeper["1. Quality Gate"]
            BuildTest["Matrix Build & Tests<br/>(Node 22.x, 24.x & 26.x)<br/>• fail-fast: true"]
            HealthCheck["Health Check (health-check)<br/>• Waits for Build & Tests<br/>• Evaluates health grade (A–F)<br/>• Comments report to PR<br/>• Blocks grades below MIN_PASSING_GRADE"]
        end

        subgraph Versioning["2. Versioning Engine"]
            Semantic["Semantic Release (release)<br/>• Analyzes commit history<br/>• Calculates next version<br/>• Tags Git & updates CHANGELOG.md"]
        end

        subgraph Deployment["3. Branching Deployment (.github/actions/*)"]
            DeployWeb["deploy-web<br/>(Netlify / GitHub Pages / Firebase / Azure)"]
            PublishNPM["publish-npm<br/>(NPM Registry + VitePress Docs)"]
            ReleaseElec["release-electron<br/>(Multi-OS Matrix & GH Releases)"]
            ReleaseExt["release-extension<br/>(Zipped Extension & GH Releases)"]
        end
    end

    PR --> BuildTest
    PushDev --> BuildTest
    PushMaster --> BuildTest

    BuildTest -->|Passes| HealthCheck
    BuildTest -.->|Fails| FailCI[Pipeline Fails & Early Exit]

    HealthCheck -->|Fails Grade Threshold| FailGate[Release Blocked]
    HealthCheck -->|Passed & Branch Push| Semantic

    Semantic -->|Web App Target| DeployWeb
    Semantic -->|Plugin Target| PublishNPM
    Semantic -->|Electron Target| ReleaseElec
    Semantic -->|Extension Target| ReleaseExt
```

---

## How It Works

### 1. The CI Gatekeeper (`build-and-test` & `health-check`)

Every push and pull request executes through continuous integration with strict **early-exit fail-fast** mechanisms:

1. **Matrix Build & Tests (`build-and-test`):**
   - Compiles all workspaces and the root app across supported Node.js versions (22.x, 24.x, 26.x) and runs unit test suites.
   - **`fail-fast: true`:** If any Node runner fails, the entire matrix cancels immediately.
2. **Health Check (`health-check`):**
   - **`needs: build-and-test`:** Only starts **after** matrix builds and tests pass completely.
   - Runs linters (ESLint incl. template a11y rules, Stylelint), TypeScript type-checking, code formatting (Prettier), and dependency audits.
   - Formats a complete markdown health report and calculates an overall grade (A–F).
   - **Dependency grading:** Vulnerabilities in production dependencies cap the grade (critical → D, which fails the gate; high → C; moderate → B; low → no effect). Dev-only vulnerabilities and outdated packages are reported for visibility but never affect the grade; outdated packages only warn when a major version behind.
   - **On Pull Requests:** Posts or updates a single pinned summary comment on the PR.
   - **On Branch Pushes (`master`/`dev`):** Publishes the report to the GitHub Actions Job Summary.
   - **Release Gate:** Enforces the minimum passing grade (`MIN_PASSING_GRADE`). If the grade drops below the passing threshold, the CI step fails with exit code 1, which blocks semantic versioning and deployment from ever starting.
3. **Node.js versions:**
   - The `build-and-test` matrix covers every supported Node.js LTS line: 22.x, 24.x and 26.x.
   - Single-version jobs (`health-check`, `release`, and every deploy/publish job through the `setup-node-build` default) run on **24.x**, matching `.nvmrc`.
   - `engines.node` in `package.json` is `>=22.13.0`, the lowest Node 22 release every dependency supports.
   - Node 22 reaches end-of-life on **2027-04-30**. Drop `22.x` from the matrix and raise `engines.node` then.

---

### 2. The Versioning Engine (`release`)

The versioning job runs sequentially in the same workflow after `health-check`:

- **Dependency:** `needs: health-check` — only triggers when quality checks satisfy minimum passing requirements on `master`, `main`, `dev`, or `development`.
- **Execution:**
  1. `semantic-release` analyzes commit messages since the last release according to [Conventional Commits](https://www.conventionalcommits.org/).
  2. It computes the appropriate version bump (`feat:` $\rightarrow$ minor, `fix:` $\rightarrow$ patch, `BREAKING CHANGE:` $\rightarrow$ major).
  3. Updates `package.json`, generates `CHANGELOG.md`, tags the Git repository, and publishes GitHub Release notes.
  4. Emits `new_release_published` and `new_release_version` outputs to downstream deployment jobs.

---

### 3. Modular Deployment Jobs (`.github/actions/*`)

Deployment logic is modularized into reusable **composite actions**, keeping target-specific shell scripts and cloud CLI steps completely separate and maintainable:

| Action                    | Target         | Behavior                                                                                                                   |
| :------------------------ | :------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **`setup-node-build`**    | All            | Shared setup for Node.js caching, dependency installation (`npm ci`), and build execution.                                 |
| **`deploy-netlify`**      | Web App        | Deploys to Netlify, creating the site on first deploy (preview URL on PRs, staging on `dev`, production on `main`).        |
| **`deploy-github-pages`** | Web App / Docs | Configures GitHub Pages, uploads dist artifact, and triggers deployment.                                                   |
| **`deploy-firebase`**     | Web App        | Deploys to Firebase Hosting (ephemeral preview channels on PRs, staging channel on `dev`, live on `main`).                 |
| **`deploy-azure`**        | Web App        | Deploys to Azure Static Web Apps (preview slot on PRs, staging on `dev`, production on `main`).                            |
| **`publish-npm`**         | Plugin         | Handles `--dry-run` on PR/dev, live publishing to NPM on `main`, and optional VitePress docs deployment.                   |
| **`release-electron`**    | Desktop        | Multi-OS build matrix (`ubuntu`, `windows`, `macos`), packaging native installers, and uploading assets to GitHub Release. |
| **`release-extension`**   | Extension      | Compiles extension, packages `.zip` archive, and uploads to GitHub Release.                                                |

---

#### Netlify setup

Nothing needs creating in Netlify. In the GitHub repo, under **Settings > Secrets and variables > Actions**, add:

| Name                 | Kind     | Required | Value                                                                                            |
| :------------------- | :------- | :------- | :----------------------------------------------------------------------------------------------- |
| `NETLIFY_AUTH_TOKEN` | Secret   | Yes      | A Netlify personal access token. One token can serve every project.                              |
| `NETLIFY_SITE_NAME`  | Variable | No       | The site's subdomain. Defaults to `<owner>-<repo>`; update it if you rename the site in Netlify. |

If the token can already see a site with that name, the pipeline deploys to it. Don't also link the repo to that site in Netlify, or every push builds twice.

---

### 4. Environment & Deployment Behaviors

| Stage                                     | Pull Request (PR)            | `dev` / Staging                    | `master` / Production                   |
| :---------------------------------------- | :--------------------------- | :--------------------------------- | :-------------------------------------- |
| **Health Check (`npm run health-check`)** | 🩺 **Runs & comments on PR** | 🩺 **Runs & gates release**        | 🩺 **Runs & gates release**             |
| **NPM Package Publishing**                | 🧪 **Dry Run** (`--dry-run`) | 🧪 **Dry Run** (`--dry-run`)       | 🚀 **Live Publish** (`--access public`) |
| **VitePress Docs Deployment**             | ⏭️ Skipped                   | ⏭️ Skipped                         | 🚀 **Deployed to GitHub Pages**         |
| **Semantic Release Tag**                  | ⏭️ Skipped                   | 🏷️ Prerelease tag (`v1.0.0-dev.1`) | 🏷️ Official release tag (`v1.0.0`)      |
| **Web Hosting (Netlify/Firebase/Azure)**  | 🌐 Ephemeral preview URL     | 🌐 Deploys to Staging channel      | 🌐 Deploys to Live / Production         |
| **Electron & Extensions**                 | 📦 Local build check         | 📦 Pre-release GitHub Release      | 📦 Official Latest GitHub Release       |

---

## Developer & Agent Responsibilities

> [!IMPORTANT]  
> Because this system is completely automated and sequential, your primary responsibility is to **write meaningful commit messages** following the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/). Do not attempt to manually bump versions in `package.json` or manually create release tags.

### Commit Types and Release Triggers

#### Triggers a Release

- **`feat:`** - A new feature. Triggers a **MINOR** version bump (e.g., `1.0.0` $\rightarrow$ `1.1.0`).
- **`fix:`** - A bug fix. Triggers a **PATCH** version bump (e.g., `1.0.0` $\rightarrow$ `1.0.1`).
- **`perf:`** - A code change that improves performance. Triggers a **PATCH** version bump.
- **`BREAKING CHANGE:`** (or `!` after prefix like `feat!:`) - An API breaking change. Triggers a **MAJOR** version bump (e.g., `1.0.0` $\rightarrow$ `2.0.0`).

#### Does NOT Trigger a Release (Safe for internal updates)

- **`docs:`** - Documentation-only changes.
- **`chore:`** - Changes to build process, auxiliary tools, or dependencies.
- **`style:`** - Formatting, whitespace, or missing semi-colons.
- **`refactor:`** - Code changes that neither fix a bug nor add a feature.
- **`test:`** - Adding or updating test suites.
- **`ci:`** - Changes to CI/CD workflows and configuration scripts.

---

### Example Commit Commands

To update documentation without triggering a release:

```bash
git commit -m "docs: update readme with new API instructions"
```

To add a new feature that will be automatically deployed:

```bash
git commit -m "feat: add user authentication"
```
