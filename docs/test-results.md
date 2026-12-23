# Test Results

 [Local setup](#1-local-lab-setup) · [Azure network and VM](#2-azure-network-and-vm) · [Security logging](#3-security-logging) · [Key Vault access](#4-key-vault-access)

## Local lab setup

**Windows Server in VirtualBox.** I set up the local machine with Windows Server 2025, two CPUs, 4 GB of memory, and NAT networking.

[Local Windows machine settings](images/test-results/lab-virtualbox-setup.webp)

## Azure network and VM

**Network built with Bicep.** I created the lab network and connected the Azure machine to the subnet so its traffic followed the subnet's security rules.

[Subnet and traffic rules](images/test-results/azure-vm-subnet-and-nsg.webp)

**Remote administration.** I confirmed the machine name with Azure Run Command and verified that the network rules blocked public Remote Desktop access.

[Run Command returned the machine name](images/test-results/vm-run-command-hostname.webp)

## Security logging

**Azure activity.** I connected Azure Activity to Microsoft Sentinel to track changes to Azure resources.

[Azure Activity connector](images/test-results/sentinel-azure-activity-connector.webp)

**One place for both sets of logs.** I connected the local machine through Azure Arc and configured both Windows machines to send security logs to the same workspace.

[Log collection from both machines](images/test-results/windows-security-dcr-routing.webp)

**Events from both machines.** My query returned **173 events from the Azure machine** and **40 from the local machine**.

[Security event counts for both machines](images/test-results/windows-security-two-hosts.webp)

## Key Vault access

**Test user permissions.** I let a test user view the lab resources. Azure role-based access control (RBAC) still blocked the user from seeing the list of secrets.

[Test user blocked from viewing secrets](images/test-results/key-vault-rbac-denial.webp)

**Firewall rule cleanup.** I removed my laptop's public IP rule and kept the lab subnet allowed.

[Firewall rules after laptop IP removal](images/test-results/key-vault-subnet-after-ip-removal.webp)

**Admin laptop blocked.** I retried from my laptop while signed in as the lab admin. The firewall blocked the request.

[Firewall blocked the admin laptop](images/test-results/key-vault-firewall-denial.webp)

**Azure machine still allowed.** The Azure machine was able to read the test secret using its managed identity.

[Azure machine successfully read the test secret](images/test-results/key-vault-managed-identity-pass.webp)
