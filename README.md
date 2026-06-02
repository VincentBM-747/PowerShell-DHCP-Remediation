# Automatic DHCP Remediation Using PowerShell and GPO

## Overview

This project addresses a recurring issue where users manually configured static IP addresses on their workstations, preventing successful domain authentication and generating repetitive support tickets.

To solve this issue, a PowerShell script was deployed through Group Policy Objects (GPO) to automatically restore DHCP settings during computer startup.

## Technologies Used

- Windows Server 2022
- Active Directory
- Group Policy Management (GPO)
- PowerShell

## Features

- PowerShell startup script
- Automatic DHCP activation
- Removal of static DNS settings
- Domain-wide deployment using Group Policy
- Automated network configuration correction

## Skills Demonstrated

- PowerShell Scripting
- Active Directory Administration
- Group Policy Management
- Process Automation
- Incident Resolution
- Troubleshooting

## Project Architecture

```text
Workstation Startup
        │
        ▼
PowerShell Script
        │
        ▼
Enable DHCP
        │
        ▼
Remove Static DNS Entries
        │
        ▼
Restore Domain Connectivity
```

## Problem Statement

Users frequently configured static IP addresses on their computers.

As a result:

- Domain authentication failed
- Network access became unreliable
- Helpdesk tickets increased
- Additional administrative intervention was required

## Solution

A PowerShell script was created and deployed through a Group Policy startup script.

The script automatically:

- Detects network adapters
- Enables DHCP if disabled
- Removes static DNS configuration
- Restores default network settings

## Deployment Process

### Step 1 - Create the PowerShell Script

Create the script inside the SYSVOL folder.

### Step 2 - Create a Group Policy Object

Create a dedicated GPO for workstation startup.

### Step 3 - Configure Startup Script

Assign the PowerShell script as a startup script.

### Step 4 - Enable PowerShell Script Execution

Configure Group Policy settings to allow PowerShell execution.

### Step 5 - Validate Deployment

Restart workstations and verify successful execution.

## Screenshots

### PowerShell Script

![PowerShell Script](powershell-script.png)

### SYSVOL Deployment

![SYSVOL Deployment](sysvol-deployment.png)

### GPO Configuration

![GPO Configuration](gpo-configuration.png)

### Startup Script Configuration

![Startup Script Configuration](startup-script.png)

### Successful Execution

![Successful Execution](successful-execution.png)

## Project Outcome

Successfully automated the remediation of network configuration issues, reducing support requests and ensuring reliable domain authentication for all users.
