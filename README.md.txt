 Azure Windows VM Deployment &   Administration

 Project Overview
 This is a hands-on Microsoft Azure learning project focused on deploying and administering a Windows Server virtual machine.

 The project demonstrates fundamental Azure infrastructure, networking, security configuration, remote connectivity, and Windows Server administration.

  Technologies Used
- Microsoft Azure
- Azure Virtual Machines
- Windows Server 2025 Datacenter Azure Edition
- Azure Virtual Network (VNet)
- Subnets
- Network Security Groups (NSG)
- Remote Desktop Protocol (RDP)
- PowerShell
- Windows Server Manager

  Azure Infrastructure
| Resource | Configuration |
|---|---|
| Resource Group | rg-smallbusiness-az900 |
| Virtual Machine | vm-smallbusiness01 |
| Region | Central India |
| Operating System | Windows Server 2025 |
| VM Size | Standard D2ls v5 |
| Virtual Network | vnet-smallbusiness |
| Subnet | subnet-workload |
| Network Security Group | nsg-windows-vm |
| Private IP | 10.0.1.4 |

  Tasks Performed
- Created an Azure Resource Group.
- Deployed a Windows Server virtual machine.
- Configured a Virtual Network and subnet.
- Associated a Network Security Group.
- Configured an inbound RDP security rule.
- Restricted RDP access to a specific public IP address.
- Connected to the virtual machine using Remote Desktop.
- Explored Windows Server Manager and Local Server.
- Checked Windows services and Remote Desktop Services.
- Performed basic network and RDP troubleshooting.
- Deallocated the virtual machine after completing the lab.

  Troubleshooting Experience
  Worked through an RDP connectivity issue by checking:
- VM status and network configuration.
- Public IP association.
- NSG inbound security rules.
- Remote Desktop Services.
- Windows Firewall RDP rules.
- TCP port connectivity and RDP listener status.

  Security Considerations
- RDP access was restricted to a specific source IP address.
- Avoided exposing Remote Desktop access to all public IP addresses.
- Deallocated the VM after completing the practical lab.

  Project Evidence
  Screenshots and supporting notes are maintained in the project folders:
- Architecture
- Documentation
- Screenshots

  Learning Outcomes
  Gained practical experience with Azure VM deployment, cloud networking, NSG configuration, remote administration, Windows Server and troubleshooting.

 Disclaimer
 This project was created as a personal learning lab for Azure and Windows Server administration. It is not a production deployment.