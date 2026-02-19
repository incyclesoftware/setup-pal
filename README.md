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

## Version Tagging

This repository uses semantic versioning to tag releases. When creating a new release, apply the following three tags to allow users to pin to the major version and automatically receive updates:

For a release with version `v1.2.3`, create tags:
```bash
git tag v1.2.3
git tag -f v1.2
git tag -f v1
git push origin v1.2.3 v1.2 v1
```

This tagging strategy enables users to:
- **Pin to a specific release**: `uses: incyclesoftware/setup-pal@v1.2.3`
- **Pin to the latest patch**: `uses: incyclesoftware/setup-pal@v1.2`
- **Pin to the latest minor/patch**: `uses: incyclesoftware/setup-pal@v1`

By pinning to `v1`, users will always get the latest features and bug fixes within the major version, while avoiding breaking changes.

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


