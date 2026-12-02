# Azure Static Web App Example

> **Status:** The original Azure DevOps project is retired. This repo is a reference snapshot. The pipelines do not run.

This repo is a Next.js static site with an Azure Functions API. It deploys to Azure Static Web Apps. Each pull request gets its own ephemeral environment. The pipeline tests that environment with Cypress and Lighthouse before merge.

## Architecture

![Overview](docs/assets/blueprints/overview.png)

- The static web app serves the HTML, CSS and JavaScript.
- A linked Azure Function app serves requests to `/api/*`.
- A system-assigned managed identity gives the function app access to other resources.
- The contact form sends messages to Azure Service Bus. A dead-letter queue keeps messages that fail.

Read [docs/index.md](docs/index.md) for the authorization and contact form diagrams.

The diagrams are D2 files in [blueprints/src](blueprints/src). Run `yarn workspace blueprints build` to render them to `docs/assets/blueprints`.

## Repository layout

| Folder | Purpose |
| --- | --- |
| `web` | Next.js site, exported as static files |
| `api` | Azure Functions API |
| `messages` | Message types for Service Bus |
| `infra` | Bicep templates and Azure resource names |
| `ci` | Scripts that manage ephemeral environments |
| `e2e` | Cypress end-to-end tests |
| `lighthouse` | Lighthouse audit with score thresholds |
| `blueprints` | D2 architecture diagrams |
| `exec` | Shell helper shared by other workspaces |
| `.azure-pipelines` | Azure DevOps pipeline definitions |

## Pull request lifecycle

![PR pipeline](docs/assets/blueprints/ci-pr.png)

[.azure-pipelines/ci-pr.yml](.azure-pipelines/ci-pr.yml) runs on each pull request:

1. **Build.** Install dependencies, lint, build the web app and the API.
2. **Create environment.** [ci/src/createFunctionSlot.ts](ci/src/createFunctionSlot.ts) creates a function app slot named after the PR number.
3. **Deploy.** Deploy the web app to a static web app environment and the API to the slot.
4. **Link backend.** [ci/src/linkBackend.ts](ci/src/linkBackend.ts) links the slot to the static web app environment.
5. **Post link.** [ci/src/postEphemeralEnvironmentLinkToPullRequestThread.ts](ci/src/postEphemeralEnvironmentLinkToPullRequestThread.ts) posts the environment URL to the PR thread.
6. **End-to-end test.** Cypress runs against the environment URL.
7. **Lighthouse gate.** [lighthouse/src/index.ts](lighthouse/src/index.ts) audits the environment 6 times and averages the scores. The job fails if a score is below its threshold.

![Main pipeline](docs/assets/blueprints/ci.png)

[.azure-pipelines/ci.yml](.azure-pipelines/ci.yml) runs on `main`. It deploys to production, runs the same tests, and then runs [ci/src/cleanUpEphemeralEnvironments.ts](ci/src/cleanUpEphemeralEnvironments.ts). That script deletes the environments of completed and abandoned pull requests.

## Verified run

Azure DevOps run #20230726.2, July 2023. All jobs passed.

![Azure DevOps run 20230726.2](docs/assets/ado-swa-example-run.png)

Lighthouse scores, averaged over 6 runs:

| Category | Threshold | Score |
| --- | --- | --- |
| Performance | 0.9 | 0.90 |
| Accessibility | 1 | 1 |
| Best practices | 0.9 | 0.92 |
| SEO | 0.9 | 0.92 |
| PWA | 0 | 0.67 |

## Local development

Requires Node 18 and Yarn 3.

```sh
yarn install
yarn dev:web   # Next.js on port 3000
yarn dev:api   # Functions on port 7071
yarn dev       # SWA CLI proxy in front of both
```
