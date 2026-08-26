# SOC Fundamentals

## What Is a Security Operations Center?

A **Security Operations Center (SOC)** is a centralized function responsible for continuously monitoring, detecting, investigating, and responding to cybersecurity threats affecting an organization.

A SOC brings together **people, processes, and technology** to maintain visibility over an organization's security environment and reduce the impact of security incidents.

The primary objectives of a SOC are to:

- Monitor security events and alerts
- Detect suspicious and malicious activity
- Investigate potential security incidents
- Identify indicators of compromise (IOCs)
- Determine the scope and impact of incidents
- Support containment and remediation
- Escalate serious incidents when required
- Document investigations and findings
- Improve detection and response capabilities over time

A SOC does not operate only after an attack occurs. Modern SOC teams also perform proactive activities such as threat hunting, detection engineering, vulnerability monitoring, and threat intelligence analysis.

---

## People, Process, and Technology

A SOC depends on three major components:

### 1. People

Security professionals analyze alerts, investigate incidents, develop detections, perform threat hunting, and coordinate incident response.

Common SOC roles include:

- SOC Analyst
- Incident Responder
- Detection Engineer
- Threat Hunter
- Threat Intelligence Analyst
- Security Engineer
- SOC Manager

### 2. Process

Security operations require well-defined procedures for handling security events and incidents.

Common processes include:

- Alert triage
- Investigation
- Incident classification
- Escalation
- Containment
- Eradication
- Recovery
- Documentation
- Lessons learned

### 3. Technology

SOC teams use multiple security technologies to collect telemetry, detect threats, investigate activity, and respond to incidents.

Common technologies include:

- Security Information and Event Management (SIEM)
- Endpoint Detection and Response (EDR)
- Extended Detection and Response (XDR)
- Intrusion Detection and Prevention Systems (IDS/IPS)
- Firewalls
- Security orchestration and automation platforms
- Vulnerability management platforms
- Threat intelligence platforms
- Network monitoring tools

---

## How Does a SOC Work?

A typical SOC continuously collects security telemetry from different sources.

```text
Endpoints
    │
    ├── Windows Events
    ├── Linux Logs
    ├── EDR Telemetry
    │
    ▼
Network Devices
    │
    ├── Firewall Logs
    ├── IDS/IPS Alerts
    ├── DNS Logs
    └── Proxy Logs
    │
    ▼
Cloud & Applications
    │
    ├── Authentication Logs
    ├── Cloud Activity
    └── Application Logs
    │
    ▼
       SIEM
        │
        ▼
   Detection Rules
        │
        ▼
      Alert
        │
        ▼
   SOC Analyst
        │
        ├── Triage
        ├── Investigation
        ├── Enrichment
        └── Classification
        │
        ▼
   Incident Response
        │
        ├── Containment
        ├── Eradication
        └── Recovery
