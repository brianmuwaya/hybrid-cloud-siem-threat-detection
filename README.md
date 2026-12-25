
# Hybrid Cloud SIEM & Threat Detection Lab

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900)
![Wazuh](https://img.shields.io/badge/Wazuh-5.0-005571)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420)
![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project demonstrates the implementation of a hybrid cloud security monitoring environment by integrating an AWS EC2 Ubuntu instance with an on-premises Wazuh Security Information and Event Management (SIEM) platform.

The primary objective was to establish secure communication between cloud and local infrastructure, implement centralized endpoint monitoring, simulate suspicious authentication activity, and investigate the resulting security findings from a SOC analyst's perspective.

This project was independently implemented in a controlled cybersecurity lab environment to develop practical skills in cloud security, network security, SIEM administration, threat detection, and security alert investigation.

## Project Objectives

- Deploy and configure an AWS EC2 Ubuntu instance.
- Establish encrypted communication using WireGuard VPN.
- Implement least-privilege firewall access.
- Deploy and enroll a Wazuh endpoint agent.
- Verify centralized security event collection.
- Simulate unauthorized authentication activity.
- Investigate security findings using Wazuh Threat Hunting.
- Analyze MITRE ATT&CK classifications.
- Document security findings and investigation results.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud endpoint infrastructure |
| Ubuntu 24.04 LTS | Linux endpoint operating system |
| VMware Workstation | Local virtualized infrastructure |
| Wazuh 5.0 | SIEM and endpoint security monitoring |
| WireGuard | Encrypted VPN communication |
| UFW | Host-based firewall administration |
| Linux journald | Authentication and system event collection |
| Netcat | TCP connectivity verification |
| MITRE ATT&CK | Security detection classification |
| SHA-512 | Package integrity verification |

## Network Architecture

```mermaid
flowchart TD
    subgraph AWS["AWS Cloud Environment"]
        A["Ubuntu EC2 Instance"]
        B["Wazuh Agent 5.0"]
        A --- B
    end

    B --> C["WireGuard Encrypted VPN"]

    subgraph Local["On-Premises Security Lab"]
        D["UFW Firewall"]
        E["Wazuh Manager"]
        F["Wazuh Indexer"]
        G["Wazuh Dashboard"]

        D --> E
        E --> F
        F --> G
    end

    C --> D
    G --> H["SOC Alert Investigation"]
```

### Network Configuration

| Component | IP Address |
|---|---|
| AWS EC2 WireGuard Interface | 10.77.0.1 |
| Wazuh Server WireGuard Interface | 10.77.0.2 |
| Local Wazuh Dashboard | 192.168.48.10 |

## Implementation

### 1. Secure Cloud Connectivity

A WireGuard VPN tunnel was established between the AWS EC2 instance and the locally hosted Wazuh server.

Connectivity was verified using hostname resolution, ICMP testing, and TCP port connectivity tests.

The Wazuh server hostname was mapped to its WireGuard IP address on the AWS endpoint, allowing the agent to communicate using a hostname listed in the manager certificate.

![WireGuard Connectivity](screenshots/01-WireGuard-Connectivity.webp)

### 2. Firewall Configuration

UFW was configured using a default-deny incoming traffic policy.

Wazuh communication was restricted to the authorized AWS WireGuard peer rather than allowing unrestricted inbound access.

| Port | Protocol | Purpose |
|---|---|---|
| 1514 | TCP | Wazuh agent communication |
| 1515 | TCP | Wazuh agent enrollment |
| 1517 | TCP | Wazuh 5.0 HTTPS communication |

Connectivity to all three ports was verified. Port 1517 was used for the configured Wazuh 5.0 enrollment endpoint.

![Firewall Configuration](screenshots/02-Wazuh-Firewall-Rules.webp)

### 3. Wazuh Agent Deployment

The Wazuh 5.0 agent was downloaded and installed on the AWS Ubuntu endpoint.

Before installation, the package architecture and version were verified. Package integrity was checked against the vendor-provided SHA-512 checksum.

The agent was enrolled using an enrollment token generated through the Wazuh dashboard. Manager certificate verification remained enabled.

The agent service was enabled and started using systemctl.

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo systemctl is-active wazuh-agent
```

![Wazuh Agent Service](screenshots/03-AWS-Agent-Service.webp)

### 4. Centralized Endpoint Monitoring

Successful agent enrollment was verified through the Wazuh dashboard.

The AWS Ubuntu endpoint appeared as an active monitored agent with the following information:

- Agent ID: 001
- Operating System: Ubuntu 24.04 LTS
- Agent Version: 5.0.0
- Connection Status: Active
- WireGuard IP Address: 10.77.0.1

![Active Wazuh Agent](screenshots/03-Wazuh-Agent-Connected.webp)

## Security Detection Simulation

### Scenario: Unauthorized Sudo Attempt

A controlled authentication failure was generated on the AWS Ubuntu endpoint to validate the effectiveness of centralized security monitoring.

The simulation attempted sudo validation using the unprivileged nobody account.

```bash
sudo -k
sudo -u nobody -k sudo -v
```

The operating system denied the request because the nobody account was not authorized to execute sudo.

The authentication event was verified using Linux system logs.

```bash
sudo journalctl -t sudo --since "5 minutes ago" --no-pager
```

![Unauthorized Sudo Simulation](screenshots/05-Sudo-Simulation.webp)

## Threat Detection and Investigation

The Wazuh agent collected the authentication event and transmitted it to the locally hosted Wazuh manager through the encrypted WireGuard tunnel.

The resulting security finding was identified using the Wazuh Threat Hunting interface.

![Wazuh Security Events](screenshots/04-Wazuh-Security-Events.webp)

![Security Detection](screenshots/06-Security-Detection.webp)

### Investigation Query

```text
wazuh.rule.title: "Failed authentication attempt - nobody"
```

### Investigation Findings

| Field | Result |
|---|---|
| Alert Title | Failed authentication attempt - nobody |
| Agent ID | 001 |
| Event Category | Authentication |
| Event Action | authentication-failure |
| Event Outcome | Failure |
| User Account | nobody |
| Requested Privileged Account | root |
| Process | sudo |
| Process ID | 5513 |
| Command | validate |
| Log Source | journald |
| Severity | Low |
| Alert Classification | True positive - controlled simulation |

### Original Event Message

```text
nobody : command not allowed ;
TTY=pts/1 ;
PWD=/home/ubuntu/wazuh-installation ;
USER=root ;
COMMAND=validate
```

![Alert Investigation - Event Details](screenshots/07-Alert-Investigation.webp)

![Alert Investigation - Rule Details](screenshots/07.02-Alert-Investigation.webp)

## MITRE ATT&CK Analysis

Wazuh automatically associated the authentication failure with the following MITRE ATT&CK classification:

| Classification | Value |
|---|---|
| Tactic | Credential Access |
| Tactic ID | TA0006 |
| Technique | Brute Force |
| Technique ID | T1110 |

Although Wazuh mapped the event to the Brute Force technique, a single failed sudo validation attempt does not establish that a brute-force attack occurred.

This demonstrates the importance of validating automated SIEM classifications against the original event, surrounding activity, and investigative context before determining the nature of a potential security incident.

![MITRE ATT&CK Mapping](screenshots/08-MITRE-ATTACK-Mapping00.webp)

## Incident Assessment

The investigation confirmed that the unauthorized sudo validation attempt was successfully denied by the operating system and detected by Wazuh.

No successful privilege escalation occurred during the controlled test.

Because the activity was intentionally generated within an authorized lab environment, containment and remediation were not required.

| Assessment | Result |
|---|---|
| Security Event Detected | Yes |
| Unauthorized Request Denied | Yes |
| Successful Privilege Escalation | No |
| Containment Required | No |
| Investigation Status | Closed - controlled simulation |

## Detection Performance

| Metric | Observed Result |
|---|---|
| Original Event Time | 23:25:06 |
| Security Finding Timestamp | 23:25:16.378 |
| Observed Event-to-Finding Delay | Approximately 10.4 seconds |

The observed delay represents the difference between the recorded event time and the Wazuh finding timestamp for this individual test. It is not a formal performance benchmark.

## Challenges and Troubleshooting

### Firewall Connectivity

Initial TCP connectivity tests to the Wazuh server timed out because the required incoming traffic was blocked by the default-deny firewall policy.

The issue was resolved by implementing interface-specific firewall rules restricted to the authorized WireGuard peer.

### Agent Version Compatibility

The locally hosted Wazuh infrastructure was running version 5.0.0. A matching Linux agent package was identified, downloaded, verified, and installed.

### Certificate and Hostname Configuration

The WireGuard IP address was not listed among the available manager certificate addresses.

The issue was resolved by configuring local hostname resolution on the AWS endpoint so that the certificate-listed manager hostname resolved to the WireGuard IP address.

### Agent Enrollment

The initial installation did not include an enrollment token. The agent package was subsequently configured using a valid token generated through the Wazuh dashboard.

Successful enrollment and connectivity were verified through the agent service logs and dashboard.

## Skills Demonstrated

- Cloud security monitoring
- AWS EC2 administration
- Secure network architecture
- WireGuard VPN configuration
- Host-based firewall administration
- Linux system administration
- SIEM deployment and administration
- Endpoint security monitoring
- Security log analysis
- Threat hunting
- SOC alert triage and investigation
- MITRE ATT&CK analysis
- Technical troubleshooting
- Security incident documentation

## Project Results

- Successfully integrated cloud and on-premises security infrastructure.
- Established encrypted communication between the AWS endpoint and local SIEM.
- Implemented restricted firewall access.
- Successfully deployed and enrolled a Wazuh 5.0 endpoint agent.
- Verified centralized security event collection.
- Detected and investigated a simulated unauthorized authentication attempt.
- Validated end-to-end security monitoring functionality.

## Future Improvements

- Simulate SSH brute-force activity in an authorized environment.
- Implement and validate file integrity monitoring.
- Develop additional threat hunting queries.
- Investigate suspicious process execution.
- Explore vulnerability detection and security configuration assessments.
- Develop incident response playbooks.
- Expand monitoring to additional Windows and Linux endpoints.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [WireGuard Documentation](https://www.wireguard.com/)
- [MITRE ATT&CK - T1110](https://attack.mitre.org/techniques/T1110/)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)

## Disclaimer

This project was conducted in a personally controlled cybersecurity lab environment for educational and professional development purposes. All security simulations were authorized and performed against infrastructure under my control.

## Author

**Brian Muwaya**

Cybersecurity | Security Operations | Cloud Security | Blue Team
