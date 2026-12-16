# Task 4: Setup and Use a Firewall on Windows

## Objective
To configure and test basic firewall rules to allow or block network traffic using Windows Defender Firewall.

## Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

## Introduction
A firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

In this task, I used Windows Defender Firewall to configure an inbound rule to block TCP traffic on port 23 (Telnet).

## Steps Performed

### 1. Open Windows Defender Firewall
- Opened Windows Defender Firewall with Advanced Security using `wf.msc`.
- Checked the firewall status and existing security configuration.

### 2. View Existing Firewall Rules
- Viewed the existing Inbound Rules.
- Viewed the existing Outbound Rules.
- Checked the enabled status and actions of firewall rules.

### 3. Create a Firewall Rule
Created a new inbound firewall rule with the following configuration:

| Parameter | Value |
|---|---|
| Rule Name | Block Telnet Port 23 |
| Direction | Inbound |
| Protocol | TCP |
| Local Port | 23 |
| Action | Block |
| Profiles | All |

### 4. Verify the Firewall Rule

Used the following PowerShell command:

powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"


Verified the port and protocol configuration:

powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23" | Get-NetFirewallPortFilter


**Verification Results:**
- Enabled: True
- Direction: Inbound
- Action: Block
- Protocol: TCP
- Local Port: 23
- Primary Status: OK

### 5. Test Network Connectivity

Used PowerShell to test connectivity to port 23:

powershell
Test-NetConnection <TARGET-IP> -Port 23


**Observed Results:**
- TCP connection failed.
- Ping test failed.
- DestinationHostUnreachable was reported.
- TcpTestSucceeded: False.

Note: The target was unreachable during testing, so the result alone does not confirm that the firewall rule caused the connection failure.

### 6. Remove the Temporary Firewall Rule

After testing, removed the temporary firewall rule using:

powershell
Remove-NetFirewallRule -DisplayName "Block Telnet Port 23"


Verified the removal using:

powershell
Get-NetFirewallRule -DisplayName "Block Telnet Port 23"


PowerShell reported that no matching firewall rule was found, confirming its removal.

## Key Concepts Learned
- Firewall configuration
- Inbound and outbound rules
- TCP protocol and port numbers
- Network traffic filtering
- Windows PowerShell firewall commands
- Blocking unwanted network connections

## Outcome
Successfully created and verified an inbound firewall rule to block TCP traffic on port 23. Tested network connectivity and removed the temporary firewall rule after completing the configuration.

## Conclusion
This task provided practical experience in managing Windows Defender Firewall. I learned how to view existing firewall rules, create blocking rules, verify configurations using PowerShell, test network connectivity, and remove temporary rules.
