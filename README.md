# Hi 👋, Welcome to DevOps Shield!

> DevOps Shield - Your Business. We Protect It. Our mission is to empower and protect every organization with innovative cybersecurity for DevOps.

## Get started

| I want to | Guide |
|-----------|-------|
| Choose how to install DevOps Shield | [Install DevOps Shield](https://www.devopsshield.com/en-CA/docs/guides/install) ([français](https://www.devopsshield.com/fr-CA/docs/guides/install)) |
| Install the `dos` CLI and run a first scan | [Install the CLI](https://www.devopsshield.com/en-CA/docs/guides/install-cli), then [First scan with the CLI](https://www.devopsshield.com/en-CA/docs/guides/first-scan-cli) |
| Onboard and scan from the Web Portal | [First scan in the Web Portal](https://www.devopsshield.com/en-CA/docs/guides/first-scan-webportal) |
| Use DevOps Shield from an AI agent | [MCP quickstart](https://www.devopsshield.com/en-CA/docs/guides/mcp) |
| Scan a GitHub organization from GitHub Actions | [GitHub Action with your own read-only GitHub App](support/github-action/README.md) |

Releases on this repository carry the `dos` CLI archives, the Compose bundle, `SHA256SUMS`
and Cosign bundles. Verify a download with the steps in the CLI guide before you run it.

![github-repo-headline](https://user-images.githubusercontent.com/10718943/206182817-8e0ad5e7-cd76-4918-801a-c41a06c254ad.png)

## Azure Marketplace Support

For Azure Marketplace support please follow the guide from [here](https://github.com/devopsshield/devops-shield/tree/main/support/azure-marketplace).

## GitHub Action Support

The [DevOps Shield Security Scan](https://github.com/marketplace/actions/devops-shield-security-scan) action scans one GitHub organization on github.com from a GitHub Actions workflow and writes SARIF and CSV reports on your runner. DevOps Shield does not operate a hosted GitHub App: you create a read-only GitHub App in your own organization, store its private key in a protected environment, and mint a one-hour installation token for each scan.

Follow the walkthrough [here](https://github.com/devopsshield/devops-shield/tree/main/support/github-action). The canonical guide is [Run the Action with Your Own Read-Only GitHub App](https://github.com/devopsabcs-engineering/devopsshield-scan-action/blob/main/docs/GITHUB_APP_PATTERN.md).

To scan an Azure DevOps organization from Azure Pipelines, use the [DevOps Shield Security Scanner](https://marketplace.visualstudio.com/items?itemName=DevOpsShield.DevOpsShield-SecurityScanner) extension.

## Docker Hub Support

For Docker Hub support please follow the guide from [here](https://github.com/devopsshield/devops-shield/tree/main/support/docker-hub).

## One DevOps Shield Virtual Machine Support

For support for your *One DevOps Shield Virtual Machine*, follow the guide from [here](https://github.com/devopsshield/devops-shield/tree/main/support/one-dos-vm).
