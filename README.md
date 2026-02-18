# InCycle Software PAL Attachment Action

This repository provides a reusable GitHub Actions composite action to attach the InCycle Software Partner ID (PAL) to your deployment identity in Azure. This is required for InCycle to provide support and services for your Azure environment.
## What is PAL (Partner Admin Link)?

Partner Admin Link (PAL) is a Microsoft Azure feature that allows customers to associate their Azure subscriptions with a Microsoft partner. This association enables InCycle Software to provide you with enhanced support, insights, and benefits, while ensuring your privacy and security. No additional permissions are granted to InCycle by this association.
## Prerequisites
- Azure CLI must be installed on the runner.
- The runner must be authenticated to Azure (e.g., using OIDC or `az login`).
- The identity must have permission to manage the management partner resource.
## Usage

Add the following step to your GitHub Actions workflow, referencing the action from the InCycle Software public repository:

```yaml
- name: Attach InCycle Software PAL
  uses: incyclesoftware/setup-pal@main
  with:
    partner-id: '2450255' # or '784213' for Canada
```
- The `partner-id` input is optional and defaults to `2450255` (US). Only `2450255` (US) or `784213` (Canada) are accepted.
- The action will fail if any other value is provided.

## Security & Privacy
- Associating your deployment identity with InCycle Software via PAL does not grant InCycle access to your resources.
- The association is used for support, reporting, and Microsoft partner benefits only.

## Troubleshooting
- Ensure you are authenticated to Azure before running the step.
- Ensure your identity has permission to manage the management partner resource.

## FAQ
**Q: What if I already have a partner linked?**
A: The action will update the link to InCycle Software if a different partner is currently associated.

**Q: Does this give InCycle access to my Azure resources?**
A: No. PAL is for support and reporting only. No permissions are granted to InCycle.

**Q: Who can I contact for support?**
A: Please contact InCycle Software support for any questions or issues.
