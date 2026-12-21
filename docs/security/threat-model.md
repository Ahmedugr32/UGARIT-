# Security Threat Model

## 1. Objective
Protect user assets, system integrity, confidentiality, availability, and financial-record correctness. Security must account for realistic adversaries and operational mistakes, not only protocol attacks.

## 2. Assets
Private keys and signing credentials; reserve and custody accounts; transaction records; identity and compliance data; privileged access; software supply chain; recovery backups; governance credentials; and user communications.

## 3. Threat actors and failure sources
External attackers, malicious insiders, compromised vendors, colluding counterparties, social engineering, coercion, negligent administrators, software defects, cloud outages, and physical compromise.

## 4. Minimum controls
- least privilege and separation of duties;
- multi-party approval for high-impact actions;
- hardware-backed key protection where appropriate;
- secure development lifecycle and dependency review;
- independent penetration testing and code audit before production;
- monitored security logs with protected access;
- tested backups, recovery, and key rotation;
- incident response exercises and timely notifications;
- vulnerability disclosure and remediation tracking;
- privacy by design and data minimisation.

## 5. Critical scenarios
Stolen signing keys, malicious governance proposals, compromised update pipeline, fraudulent reserve attestations, oracle manipulation, denial of service, insider data exfiltration, supply-chain compromise, bridge exploit, and false support channels.

## 6. Security gates
No production deployment before an independently reviewed threat model, documented security architecture, penetration test, key-management assessment, incident-response exercise, recovery test, and remediation of critical and high-severity findings. An audit covers a defined scope and version; it is not a guarantee of security.
