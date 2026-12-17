# Azure Windows VM Deployment & Administration

## Project Overview
This is a hands-on Microsoft Azure learning project focused on deploying, securing, connecting to, and administering a Windows Server virtual machine.

The project demonstrates practical Azure infrastructure, networking, security configuration, remote connectivity, and Windows Server administration.

## Technologies Used
- Microsoft Azure
- Azure Virtual Machines
- Windows Server 2025 Datacenter Azure Edition
- Azure Virtual Network (VNet)
- Subnets
- Network Security Groups (NSG)
- Remote Desktop Protocol (RDP)
- Windows Server Manager
- PowerShell

## Azure Infrastructure
- Resource Group: `rg-smallbusiness-az900`
- Virtual Network: `vnet-smallbusiness`
- Subnet: `subnet-workload`
- Network Security Group: `nsg-windows-vm`
- Virtual Machine: `vm-smallbusiness01`
- Private IP: `10.0.1.4`
- Operating System: Windows Server 2025

## Key Tasks Completed
1. Created an Azure Resource Group.
2. Configured a Virtual Network and subnet.
3. Created and associated a Network Security Group.
4. Configured an inbound RDP rule restricted to an approved source IP.
5. Deployed a Windows Server 2025 virtual machine.
6. Connected to the VM using Remote Desktop.
7. Explored Server Manager and Local Server settings.
8. Checked Windows services and Remote Desktop Services.
9. Troubleshot RDP connectivity using PowerShell and network checks.
10. Deallocated the VM after completing the lab to reduce compute costs.

## Troubleshooting Experience
During the lab, I investigated an RDP connectivity issue by checking:
- VM power state
- Public IP association
- NSG inbound security rules
- Remote Desktop Services status
- Windows Firewall rules
- TCP port 3389 connectivity

This helped me understand how Azure networking and Windows Server settings work together.

## Project Structure
- `Architecture/` – Architecture diagram and notes
- `Documentation/` – Project documentation
- `Screenshots/` – Practical implementation screenshots
- `README.md` – Project overview

## Learning Outcomes
- Understanding Azure VM deployment
- Basic cloud networking and security
- NSG rule configuration
- Windows Server administration
- RDP connectivity and troubleshooting
- Practical use of PowerShell

## Project Status
Completed as a self-learning Azure lab. The virtual machine is currently deallocated.

## Disclaimer
This project was created for educational and hands-on learning purposes. It is not a production deployment.

## Architecture Diagram
The following diagram illustrates the Azure infrastructure, network configuration, security controls, and Windows Server VM connectivity.

([View Azure Architecture Diagram](Azure-Architecture-Diagram.md))

## Practical Implementation Evidence
The following screenshots demonstrate the hands-on Azure lab implementation.

### Azure Infrastructure
- Resource Group
- Virtual Network (VNet)
- Network Security Group (NSG)
- Subnet Configuration
- NSG Subnet Association

### Virtual Machine Deployment
- VM Creation
- VM Deployment
- VM Overview
- Network Configuration

### Connectivity & Windows Server Administration
- RDP Connection
- Successful RDP Login
- Server Manager Dashboard
- Windows Server Version

All 15 screenshots are available in the repository for reference.
