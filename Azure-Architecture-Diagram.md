
```mermaid
flowchart TB
    A["Microsoft Azure"] --> B["Resource Group<br/>rg-smallbusiness-az900"]

    subgraph VNET["Virtual Network: vnet-smallbusiness"]
        C["Subnet: subnet-workload<br/>10.0.1.0/24"]
        D["Network Security Group<br/>nsg-windows-vm"]
        E["Network Interface<br/>vm-smallbusiness01227"]
        F["Windows VM<br/>vm-smallbusiness01<br/>Windows Server 2025"]
        
        C --> D
        D --> E
        E --> F
    end

    B --> VNET

    G["Administrator<br/>Approved Public IP"] --> H["RDP TCP 3389<br/>Source IP Restricted"]
    H --> D

    F --> I["Private IP<br/>10.0.1.4"]
```
