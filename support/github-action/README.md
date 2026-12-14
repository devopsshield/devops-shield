# Scan a GitHub Organization from GitHub Actions with Your Own GitHub App

The [DevOps Shield Security Scan](https://github.com/marketplace/actions/devops-shield-security-scan) action runs the DevOps Shield v6 scanner against one GitHub organization on github.com and writes validated SARIF 2.1.0 and CSV reports on the runner. This guide shows how to run it on a schedule with a read-only GitHub App that you create and own.

The canonical version of this guide is [Run the Action with Your Own Read-Only GitHub App](https://github.com/devopsabcs-engineering/devopsshield-scan-action/blob/main/docs/GITHUB_APP_PATTERN.md) in the action repository. If the two differ, follow the canonical guide.

- [How it works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Step 1: Create the App](#step-1-create-the-app)
- [Step 2: Install the App](#step-2-install-the-app)
- [Step 3: Store the key in an environment](#step-3-store-the-key-in-an-environment)
- [Step 4: Schedule the scan](#step-4-schedule-the-scan)
- [Step 5: Keep the reports and track drift](#step-5-keep-the-reports-and-track-drift)
- [Rotate the private key](#rotate-the-private-key)
- [Not supported](#not-supported)
- [Azure DevOps](#azure-devops)

## How it works

DevOps Shield does not operate a hosted GitHub App. You create a GitHub App in your own organization and use it only as an identity. A workflow in your organization mints a one-hour installation token from the App and passes it to the action. The scan runs on your runners, and the reports stay in your storage.

This gives you:

- A token that cannot write, because the App holds read-only permissions only
- No personal account behind the token and no long-lived credential in the workflow
- Scheduled scans that show drift between runs
- Repository selection through the App installation

The action runs in observation mode. Results reflect only what the token could read, and an absent observation is not evidence that a control is satisfied.

## Prerequisites

- A GitHub organization on github.com. GitHub Enterprise Server and GHE.com are not supported.
- Permission to create and install a GitHub App in that organization.
- A repository in the organization to hold the scan workflow.
- A Linux runner, such as `ubuntu-24.04`. The action does not run on Windows or macOS runners.

## Step 1: Create the App

Create the App under **Organization settings > Developer settings > GitHub Apps > New GitHub App**, owned by the organization you scan.

- **GitHub App name**: any unique name, for example `contoso-devopsshield-reader`
- **Homepage URL**: your organization or repository URL
- **Webhook**: clear **Active**. This pattern uses no webhooks.
- **Where can this GitHub App be installed**: **Only on this account**

Grant exactly these permissions and nothing else:

| Settings page name | API name | Access | Needed for |
|---|---|---|---|
| Organization > Administration | `organization_administration` | Read-only | Actions policies (DOS4300, DOS4320, DOS4330); organization policy fields (unassessed) |
| Organization > Secrets | `organization_secrets` | Read-only | Organization Actions secrets (DOS4375, DOS4380, DOS4381) |
| Organization > Members | `members` | Read-only | Member loaders; avoids `403` noise, no evaluated control |
| Repository > Metadata | `metadata` | Read-only | Mandatory; repository inventory |
| Repository > Contents | `contents` | Read-only | Workflow file controls (DOS6710 to DOS6780) |
| Repository > Administration | `administration` | Read-only | Branch protection (DOS5600) and `security_and_analysis` |
| Repository > Dependabot alerts | `vulnerability_alerts` | Read-only | Dependabot alert controls (DOS5500 to DOS5575) |

Subscribe to no events. The action's [permissions reference](https://github.com/devopsabcs-engineering/devopsshield-scan-action/blob/main/docs/permissions.md) lists the API call behind each control.

Least-privilege notes:

- Grant no write permission. The action does not upload to code scanning or create check runs, so `checks` and `security_events` are not needed.
- Leave organization Variables, Dependabot secrets, Codespaces secrets and Codespaces off. No default control evaluates them, and GitHub returns variable values in clear text. Missing permissions only produce skipped `403` calls.
- A missing permission does not fail the scan. It silently removes the controls that need it.

## Step 2: Install the App

Install the App on the organization from the App's **Install App** page.

- **All repositories** gives the most complete observation and is the recommended choice.
- **Only select repositories** limits the private repositories the token can read. Organization-level controls are still evaluated because the App has organization permissions.

Repository selection limits what the token can read; it is not a scan scope. The action still scans the whole organization with that token, so repositories outside the selection produce fewer observations or none, and public repositories may still be listed through public metadata (unassessed). Treat a report from a selected-repository installation as partial for the organization.

## Step 3: Store the key in an environment

1. Generate a private key on the App settings page and download the `.pem` file.
2. In the repository that will run the scan, create an environment, for example `devopsshield`, with required reviewers or a deployment branch policy limited to the default branch.
3. Add the App client ID as the environment variable `DEVOPSSHIELD_APP_CLIENT_ID` and the full `.pem` content as the environment secret `DEVOPSSHIELD_APP_PRIVATE_KEY`.
4. Delete the downloaded `.pem` file.

Keep the key out of organization-wide secrets so that only the scan workflow can read it.

## Step 4: Schedule the scan

Add this workflow to the repository, for example as `.github/workflows/devopsshield-scan.yml`. It scans weekly and on demand.

```yaml
name: DevOps Shield scan

on:
  schedule:
    - cron: '17 3 * * 1'
  workflow_dispatch:

permissions: {}

concurrency:
  group: devopsshield-scan
  cancel-in-progress: false

jobs:
  scan:
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    environment: devopsshield
    permissions:
      contents: read
    steps:
      - name: Mint a read-only installation token
        id: app-token
        uses: actions/create-github-app-token@f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc # v3.4.0
        with:
          client-id: ${{ vars.DEVOPSSHIELD_APP_CLIENT_ID }}
          private-key: ${{ secrets.DEVOPSSHIELD_APP_PRIVATE_KEY }}
          owner: ${{ github.repository_owner }}

      - name: Scan the organization
        id: scan
        uses: devopsabcs-engineering/devopsshield-scan-action@<full-sha> # v1.0.1
        with:
          organization: ${{ github.repository_owner }}
          token: ${{ steps.app-token.outputs.token }}
          timeout-minutes: 55
```

- Replace `<full-sha>` with the 40-character commit SHA of the action release you reviewed. Do not reference the action by a tag.
- Keep `actions/create-github-app-token` pinned to the SHA shown.
- Mint the token in the step directly before the scan. `create-github-app-token` revokes it in its post step.
- Run the workflow only on `schedule`, `workflow_dispatch` or `push` to a protected branch. Never run it on `pull_request` from forks or on `pull_request_target`, because a fork could exfiltrate the token.

### Token expiry

Installation tokens expire one hour after they are minted, and the scanner cannot refresh them. Keep the action's `timeout-minutes` at or below 55 so the container stops before the token expires. If a scan of a large organization does not finish in that time, the run fails at the deadline; split the work across organizations rather than raising the timeout.

### Down-scope the token (optional)

The token gets every permission the installation holds. To state them explicitly in the workflow, add all seven `permission-*` inputs to the token step. Never add a subset: a token without one of them silently drops the controls that need it.

```yaml
        with:
          client-id: ${{ vars.DEVOPSSHIELD_APP_CLIENT_ID }}
          private-key: ${{ secrets.DEVOPSSHIELD_APP_PRIVATE_KEY }}
          owner: ${{ github.repository_owner }}
          permission-organization-administration: read
          permission-organization-secrets: read
          permission-members: read
          permission-metadata: read
          permission-contents: read
          permission-administration: read
          permission-vulnerability-alerts: read
```

The `repositories` input narrows the token to named repositories of the owner. It has the same partial-observation effect as a selected-repository installation.

### Inputs and outputs

| Input | Required | Default | Description |
|---|---|---|---|
| `organization` | Yes | | GitHub organization login |
| `token` | Yes | | GitHub App installation token or fine-grained personal access token with read-only permissions |
| `timeout-minutes` | No | `60` | Whole minutes from 1 to 360 before the container is stopped and removed |
| `image-digest` | No | | Scanner image override in the form `docker.io/devopsshield/devopsshield@sha256:<64 hex>`; tags are rejected |

The action sets `sarif-file`, `csv-file`, `results-count` and `error-count`. Findings do not fail the step. The step fails when the scanner exits non-zero, times out, is canceled, or writes no SARIF report, which usually means the token could not read the organization.

## Step 5: Keep the reports and track drift

Reports describe your organization's security posture. Upload them only when you need them, to a repository whose artifact readers you trust, and with a short retention:

```yaml
      - name: Upload reports
        if: success()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: devopsshield-reports
          path: |
            ${{ steps.scan.outputs.sarif-file }}
            ${{ steps.scan.outputs.csv-file }}
          if-no-files-found: error
          retention-days: 7
```

Each scheduled run is a point-in-time observation. To see drift, compare the reports of consecutive successful runs:

- A finding present in the new run and absent in the previous one is new.
- A finding absent in the new run is resolved only if the new run read everything the previous run read. A run with fewer permissions, fewer repositories or an earlier failure proves nothing about resolution.
- A failed or timed-out run is a gap in coverage, not a clean result. Alert on it.

Record triage in your own system of record, such as GitHub issues or Azure DevOps work items, with an owner and a due date per finding. DevOps Shield does not store triage state for this pattern.

## Rotate the private key

1. Generate a new private key on the App settings page.
2. Update the environment secret `DEVOPSSHIELD_APP_PRIVATE_KEY` with the new `.pem` content.
3. Delete the old key on the App settings page.
4. Delete the downloaded `.pem` file.

## Not supported

- A DevOps Shield-hosted, multi-tenant GitHub App. There is no vendor service that installs into your organization, receives webhooks or stores your data.
- Webhook-driven onboarding. Adding a repository to the installation takes effect at the next scheduled run.
- Repository scope selectors. The scanner always scans the whole organization with whatever the token can read.
- Token refresh during a scan.
- Running on `pull_request` from forks or on `pull_request_target`.
- GitHub Enterprise Server and GHE.com.

## Azure DevOps

To scan an Azure DevOps organization from Azure Pipelines, use the [DevOps Shield Security Scanner](https://marketplace.visualstudio.com/items?itemName=DevOpsShield.DevOpsShield-SecurityScanner) extension from the Visual Studio Marketplace.
