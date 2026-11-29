# FortiGate Firewall Security Lab

## Project Overview

This hands-on network security project was conducted as part of the Cyber Security Bootcamp at OAK Academy in October 2026.

The project focused on firewall configuration, network segmentation, access control, security policy enforcement, and traffic log analysis in an authorized training environment.

## Project Objectives

- Implement the principle of least privilege.
- Control traffic between internal network segments.
- Configure service-specific firewall policies.
- Implement internet access restrictions.
- Configure firewall security profiles.
- Validate security policies through traffic and security event logs.

## Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Fortinet FortiGate | Firewall management and security policies |
| Ubuntu Linux | Connectivity and service testing |
| Windows | Remote desktop connectivity |
| Windows Server | DNS services |
| SSH | Secure remote access |
| ICMP | Network connectivity testing |
| RDP | Remote desktop access |
| Nmap | Controlled security testing |
| EICAR | Antivirus functionality testing |

## Lab Environment

The project was conducted in a shared virtual training environment consisting of the following network segments:

- Finance Network
- Sales Network
- IT Network
- DMZ (Demilitarized Zone)

## Implementation & Testing

### 1. Firewall Policy Configuration

Configured service-specific firewall policies between internal network segments based on the principle of least privilege.

The following policy allows SSH and ICMP traffic from the Finance Linux device to the Sales Linux device. Network Address Translation (NAT) was disabled for this internal communication, and session logging was enabled.

![Firewall Policy Configuration](screenshots/01_Firewall_Policy_Configuration.png)

### 2. ICMP Connectivity Testing

Performed an ICMP connectivity test from the Finance network to the Sales Linux device.

Test results:

- Packets transmitted: 18
- Packets received: 18
- Packet loss: 0%

![ICMP Connectivity Test](screenshots/02_Finance_to_Sales_ICMP_Test.png)

### 3. SSH Connection Verification

Established a successful SSH connection from the Finance Linux device to the Sales Linux device to verify permitted remote access.

![SSH Connection Verification](screenshots/03_Finance_to_Sales_SSH_Connection.png)

### 4. Firewall Traffic Log Analysis

Filtered FortiGate Forward Traffic logs using the corresponding firewall policy ID.

The logs confirmed that SSH and ICMP traffic was accepted by the configured policy.

![SSH and ICMP Traffic Logs](screenshots/08_Finance_to_Sales_Filtered_Traffic_Logs.png)

### 5. RDP Access Control

Configured RDP access between designated Windows devices in the internal network.

The following traffic log confirms accepted RDP traffic from the Finance network to the Sales network.

![RDP Traffic Logs](screenshots/09_Finance_to_Sales_RDP_Logs.png)

### 6. AWS Traffic Blocking

Implemented a firewall policy restricting access to traffic classified as Amazon-AWS from the Sales network.

The FortiGate Forward Traffic logs confirmed that the observed Amazon-AWS connections were denied by the corresponding firewall policy.

![AWS Traffic Blocking](screenshots/15_AWS_Traffic_Blocking_Verification.png)

### 7. DNS Filtering

Configured a DNS Filter profile for the Finance network.

The following logs demonstrate permitted DNS traffic processed under the configured security policy.

![DNS Filter Traffic Logs](screenshots/16_DNS_Filter_Traffic_Logs.png)

## Additional Project Activities

The following activities are documented in the original project report:

- Web server access on ports 80, 8080, and 9090
- Virtual IP (VIP) configuration and port forwarding
- Internet access restrictions
- Application Control
- Category-based Web Filtering
- Antivirus testing using the EICAR test file
- Intrusion Prevention System (IPS) testing
- DNS translation and redirection
- DNS services within the DMZ
- Security event log filtering and verification

## Results

| Security Test | Observed Result |
|---|---|
| ICMP connectivity | Successful |
| SSH connection | Successful |
| SSH and ICMP policy verification | Accepted |
| RDP traffic verification | Accepted |
| Amazon-AWS traffic | Denied |
| DNS traffic under the configured policy | Allowed |

## Key Learnings

Through this project, I gained practical experience in:

- Firewall policy creation and management
- Network segmentation and access control
- Implementation of least privilege principles
- Network connectivity and service testing
- Security profile configuration
- Traffic log analysis and policy verification
- Technical security documentation

## Project Report

The original project report provides additional details about the project objectives, implementation, and documented results.

[View the full project report (PDF)](FortiGate_Project_Report.pdf)

## Security & Privacy

All activities were performed within an authorized educational laboratory environment.

Screenshots have been cropped and selected device identifiers have been redacted for security and privacy purposes.

Existing configurations belonging to other participants were not modified or removed.

## Author

Alparslan Kaya

Cyber Security | Cyber Defense | Security Operations

[LinkedIn](https://www.linkedin.com/in/alparslan-kaya-cyber-security-engineer/)
