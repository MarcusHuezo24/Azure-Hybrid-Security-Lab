# Azure Hybrid Cloud Security Lab
This lab connects an Azure Windows VM and a local Windows Server VM to Microsoft Sentinel. It uses Bicep to deploy the Azure network and tests how Azure RBAC, Key Vault firewall rules, and managed identities control access.

IN PROGRESS

# Architecture 
![Azure Hybrid Cloud Security Lab architecture](docs/images/Azure-Hybrid-Security-Lab-Architecture.drawio.png)

# What I built and verified
- Azure network and VM. Deployed a virtual network, subnet, and network security group in West US 2 using main.bicep. Verified the subnets Key Vault endpoint and confirmed through effective security rules that TCP 3389 was blocked from the internet. Used Azure Run Command for administration.

- Hybrid log collection. Onboarded a local VirtualBox VM running Windows Server 2025 to Azure Arc. Verified an Azure tag update in AzureActivity and Windows Security events from both hosts in SecurityEvent using Azure Monitor Agent and a shared data collection rule.

- Key Vault access controls. Used a temporary Reader assignment to confirm that a test user could view the resource group while Azure RBAC blocked access to the Secrets list. Removed the assignment after testing. Verified that removing the laptops public IP rule blocked browser access while the Azure VM’s managed identity could still read a dummy secret through the allowed subnet.

- Azure Policy. Assigned the built-in Key Vault RBAC policy in Audit mode at the lab resource group. Verified that Azure Policy evaluated the lab vault as Compliant.

# Validation and Current Work
See [Test results](docs/test-results.md) for the network, logging, Key Vault, and Azure Policy checks.

# Referneces 
 - https://learn.microsoft.com/en-us/azure/templates/microsoft.network/2024-05-01/virtualnetworks?pivots=deployment-language-bicep
 - https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if?tabs=azure-cli%2CCLI
 - https://learn.microsoft.com/en-us/azure/azure-arc/servers/onboard-portal?tabs=win-manual%2Clinux-manual
 - https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users
 - https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide?tabs=azure-cli
 - https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/tutorial-windows-managed-identities-vm-access?pivots=identity-windows-mi-vm-access-data-lake
 - https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting?tabs=bicep
 - https://learn.microsoft.com/en-us/azure/key-vault/general/azure-policy

