# Manual bootstrap
- 2026-12-16: tap-lab management group created by hand under Tenant Root; owned by the tenant's Global Admin. Terraform manages everything beneath it.
- 2026-12-16: sub-lab-management created by hand (az account alias), billed to TAP, parent tap-lab. Holds Terraform state and pipeline identities.
- 2026-12-16: Workstation: Python 3.12 only (Store 3.13 removed); pipx in C:\tools\pipx; a PowerShell profile function replaces the broken checkov.cmd wrapper.
