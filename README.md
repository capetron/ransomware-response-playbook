# Ransomware Response Playbook

A step-by-step ransomware incident response playbook covering detection, containment, eradication, recovery, and lessons learned. Includes a decision tree for payment considerations, FBI reporting checklist, insurance notification procedures, and communication templates for stakeholders.

## Table of Contents

- [Purpose and Scope](#purpose-and-scope)
- [Ransomware Response Phases](#ransomware-response-phases)
- [Phase 1: Detection and Identification](#phase-1-detection-and-identification)
- [Phase 2: Containment](#phase-2-containment)
- [Phase 3: Eradication](#phase-3-eradication)
- [Phase 4: Recovery](#phase-4-recovery)
- [Phase 5: Post-Incident / Lessons Learned](#phase-5-post-incident--lessons-learned)
- [Pay vs. Do Not Pay Decision Tree](#pay-vs-do-not-pay-decision-tree)
- [FBI and Law Enforcement Reporting](#fbi-and-law-enforcement-reporting)
- [Insurance Notification Checklist](#insurance-notification-checklist)
- [Communication Templates](#communication-templates)
- [Ransomware Prevention Checklist](#ransomware-prevention-checklist)
- [About Petronella Technology Group](#about-petronella-technology-group)

## Purpose and Scope

This playbook provides a structured, repeatable process for responding to ransomware incidents. It is designed for IT teams, managed service providers, and organizations of any size that need a clear plan before, during, and after a ransomware event.

Ransomware attacks increased over 70% year-over-year. The average downtime from a ransomware attack exceeds 20 days. Having a tested playbook reduces both recovery time and total cost of an incident.

**This playbook covers:**
- Active ransomware infections (files encrypted, ransom note displayed)
- Ransomware with data exfiltration (double extortion)
- Wiper malware disguised as ransomware
- Pre-ransomware activity (lateral movement detected before encryption)

## Ransomware Response Phases

```
DETECTION --> CONTAINMENT --> ERADICATION --> RECOVERY --> LESSONS LEARNED
  (0-1 hr)     (1-4 hrs)      (4-48 hrs)    (1-14 days)    (within 30 days)
```

## Phase 1: Detection and Identification

**Goal:** Confirm ransomware infection, determine scope, and activate the incident response team.

### Immediate Actions (First 15 Minutes)

- [ ] **Confirm the alert is real** -- Verify the ransom note, encrypted files, or unusual file extensions are not a false positive
- [ ] **Document the ransom note** -- Photograph or screenshot the ransom note. Record the ransomware variant name, payment address, and demanded amount
- [ ] **Record the timestamp** -- Note when the infection was first detected and when encryption is believed to have started
- [ ] **Activate the incident response team** -- Notify the IR lead, IT director, CISO, legal counsel, and executive sponsor
- [ ] **Do NOT reboot infected systems** -- Encryption keys may be in memory; forensic evidence may be lost
- [ ] **Do NOT open the ransom note link** -- Do not visit the attacker's payment portal yet

### Scope Assessment (15-60 Minutes)

- [ ] **Identify affected systems** -- Determine how many endpoints, servers, and file shares are encrypted
- [ ] **Identify the ransomware variant** -- Use [ID Ransomware](https://id-ransomware.malwarehunterteam.com/) or [No More Ransom](https://www.nomoreransom.org/) to identify the strain
- [ ] **Check for data exfiltration** -- Review network logs for large outbound data transfers in the preceding 24-72 hours
- [ ] **Determine the initial access vector** -- Phishing email, RDP exposure, VPN vulnerability, supply chain compromise
- [ ] **Assess backup status** -- Verify backup integrity immediately. Are backups online, offline, or air-gapped? Were they encrypted too?
- [ ] **Check for lateral movement** -- Review AD logs, RDP logs, and EDR alerts for attacker movement

## Phase 2: Containment

**Goal:** Stop the spread of ransomware and preserve evidence.

### Network Containment

- [ ] **Isolate infected systems from the network** -- Disable network adapters or switch ports; do not power off
- [ ] **Block known malicious IPs and domains** -- Update firewall rules based on IOCs from the ransomware variant
- [ ] **Disable compromised accounts** -- Reset passwords for any accounts used by the attacker
- [ ] **Segment unaffected systems** -- Isolate critical systems (domain controllers, backup servers) from the rest of the network
- [ ] **Disable remote access** -- Shut down VPN, RDP, and remote management tools until the scope is understood
- [ ] **Preserve evidence** -- Create forensic images of infected systems before remediation begins

### Identity Containment

- [ ] **Reset the krbtgt password twice** -- Invalidate any Golden Tickets the attacker may have created (wait 12 hours between resets)
- [ ] **Reset all admin account passwords** -- Domain Admins, Enterprise Admins, service accounts
- [ ] **Revoke active sessions** -- Force re-authentication across all systems
- [ ] **Disable compromised service accounts** -- Identify and disable any service accounts used in the attack chain

## Phase 3: Eradication

**Goal:** Remove the ransomware, close the initial access vector, and eliminate persistence mechanisms.

- [ ] **Identify and close the entry point** -- Patch the exploited vulnerability, disable compromised RDP, remove phishing infrastructure
- [ ] **Remove malware from all systems** -- Run full EDR scans, use offline AV tools, or reimage compromised systems
- [ ] **Check for persistence mechanisms** -- Scheduled tasks, registry run keys, WMI subscriptions, startup folders, Group Policy logon scripts
- [ ] **Scan for additional backdoors** -- Attackers frequently install multiple access methods before deploying ransomware
- [ ] **Verify Active Directory integrity** -- Check for rogue admin accounts, modified GPOs, or unauthorized trust relationships
- [ ] **Update all IOCs in security tools** -- Ensure EDR, SIEM, and firewall rules include all indicators from this incident
- [ ] **Patch all systems** -- Apply all critical security updates before reconnecting systems to the network

## Phase 4: Recovery

**Goal:** Restore operations from clean backups or rebuilt systems.

### Recovery Priority Order

| Priority | Systems | Target RTO |
|----------|---------|------------|
| 1 | Domain controllers, DNS, DHCP | 4 hours |
| 2 | Email, authentication (MFA) | 8 hours |
| 3 | File servers, databases | 24 hours |
| 4 | Line-of-business applications | 48 hours |
| 5 | End-user workstations | 72 hours |

### Recovery Steps

- [ ] **Verify backup integrity before restoring** -- Scan backups for malware before restoration
- [ ] **Rebuild domain controllers from clean media** -- Do not restore DC backups if AD was compromised
- [ ] **Restore data from the most recent clean backup** -- Identify the last backup before the attack began
- [ ] **Rebuild compromised endpoints** -- Reimage from known-good images rather than attempting to clean
- [ ] **Validate restored data** -- Spot-check restored files to confirm they are not encrypted or corrupted
- [ ] **Re-enable network connectivity incrementally** -- Bring systems back online in stages, monitoring for re-infection
- [ ] **Monitor aggressively for 30 days** -- Increase logging, alerting, and SOC monitoring during recovery period
- [ ] **Test all systems before returning to production** -- Verify applications, services, and integrations function correctly

## Phase 5: Post-Incident / Lessons Learned

**Goal:** Document the incident, identify improvements, and update defenses.

- [ ] **Conduct a post-incident review** -- Within 2 weeks of recovery, hold a blameless retrospective with all stakeholders
- [ ] **Document the full timeline** -- Create a detailed incident timeline from initial access to full recovery
- [ ] **Calculate total cost** -- Include downtime, recovery labor, hardware replacement, legal fees, notification costs, and reputation impact
- [ ] **Update the incident response plan** -- Incorporate lessons learned into the playbook
- [ ] **Implement missing controls** -- Address the gaps that allowed the attack to succeed
- [ ] **Conduct a tabletop exercise** -- Within 90 days, run a tabletop exercise based on the real incident to test improvements
- [ ] **Brief executive leadership** -- Provide a written executive summary with costs, root cause, and remediation status

## Pay vs. Do Not Pay Decision Tree

**Important:** This is a framework for discussion, not legal advice. Always consult legal counsel and law enforcement before making payment decisions.

```
Is a free decryptor available? (Check nomoreransom.org)
  |-- YES --> Use the free decryptor. Do NOT pay.
  |-- NO
        |
        Are clean backups available for all critical data?
          |-- YES --> Restore from backups. Do NOT pay.
          |-- NO
                |
                Is the data essential for business survival?
                  |-- NO --> Accept the loss. Do NOT pay.
                  |-- YES
                        |
                        Is the attacker a sanctioned entity? (Check OFAC SDN list)
                          |-- YES --> Payment may violate federal law. Consult legal counsel immediately.
                          |-- NO / UNKNOWN
                                |
                                Has law enforcement advised against payment?
                                  |-- YES --> Follow law enforcement guidance.
                                  |-- NO
                                        |
                                        Engage professional ransomware negotiator.
                                        Document everything for insurance and legal.
                                        Payment does NOT guarantee decryption.
```

**Key considerations:**
- FBI recommends against paying ransoms but acknowledges each organization must make its own decision
- Paying funds criminal enterprises and may invite repeat attacks
- Only 65% of organizations that pay recover all their data
- OFAC may impose penalties for payments to sanctioned groups, even unknowingly

## FBI and Law Enforcement Reporting

**Report immediately.** Early engagement with law enforcement may provide decryption keys, threat intelligence, or assistance.

### FBI Reporting Checklist

- [ ] **File a report with IC3** -- [https://www.ic3.gov/](https://www.ic3.gov/) (Internet Crime Complaint Center)
- [ ] **Contact your local FBI field office** -- [https://www.fbi.gov/contact-us/field-offices](https://www.fbi.gov/contact-us/field-offices)
- [ ] **Report to CISA** -- [https://www.cisa.gov/report](https://www.cisa.gov/report)
- [ ] **Preserve all evidence** -- Do not wipe or reimage systems until law enforcement has what they need
- [ ] **Document the ransom demand** -- Amount, cryptocurrency address, communication method, deadline
- [ ] **Share IOCs with law enforcement** -- Malware hashes, IP addresses, email addresses, domain names
- [ ] **Request a FLASH alert check** -- FBI may have intelligence on the specific threat actor

### State Notification Requirements

Most states require notification of affected individuals if personal data was compromised. Timelines vary from 30 to 90 days. Consult legal counsel for your specific jurisdiction.

## Insurance Notification Checklist

- [ ] **Notify your cyber insurance carrier within 24 hours** -- Most policies require prompt notification
- [ ] **Document the policy number and carrier contact** -- Have this information readily available before an incident
- [ ] **Engage carrier-approved vendors** -- Most policies require using pre-approved IR firms, forensic investigators, and legal counsel
- [ ] **Track all costs from day one** -- Incident response, forensics, legal, notification, business interruption
- [ ] **Do NOT authorize ransom payment without carrier approval** -- Payment without prior approval may void coverage
- [ ] **Provide regular status updates to the carrier** -- Weekly updates during active response

## Communication Templates

### Internal Staff Notification

> Subject: IT Security Incident -- Action Required
>
> Our organization is currently responding to a cybersecurity incident affecting [describe scope]. Our IT team and external specialists are actively working to resolve the situation.
>
> **What you need to do:**
> - Do not attempt to access affected systems
> - Do not click on any unusual emails or links
> - Report any suspicious activity to [contact]
>
> We will provide updates every [frequency]. Your patience is appreciated.

### Customer/Client Notification

> We are writing to inform you of a cybersecurity incident that occurred on [date]. We immediately activated our incident response plan and engaged third-party cybersecurity experts.
>
> **What happened:** [Brief factual description]
> **What information was involved:** [If applicable]
> **What we are doing:** [Summary of response actions]
> **What you can do:** [Recommended protective steps]
>
> For questions, contact [dedicated hotline/email].

## Ransomware Prevention Checklist

- [ ] Maintain offline, air-gapped backups tested monthly
- [ ] Deploy EDR on all endpoints and servers
- [ ] Enforce MFA on all remote access and admin accounts
- [ ] Patch internet-facing systems within 48 hours of critical CVE publication
- [ ] Implement network segmentation between IT and OT environments
- [ ] Conduct phishing simulations quarterly
- [ ] Disable RDP on internet-facing systems or require VPN + MFA
- [ ] Implement application whitelisting on critical servers
- [ ] Review and restrict admin privileges quarterly
- [ ] Maintain a tested incident response plan with annual tabletop exercises

## Additional Resources

- [CISA Ransomware Guide](https://www.cisa.gov/stopransomware)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [No More Ransom Project](https://www.nomoreransom.org/)
- [FBI IC3 Ransomware Reporting](https://www.ic3.gov/)

## Contributing

Contributions are welcome. Please open an issue or submit a pull request with improvements, additional procedures, or corrections.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

## Professional IT Security Services

Need expert help with ransomware preparedness or incident response? **Petronella Technology Group** provides:

- [Managed IT Services](https://petronellatech.com/managed-it-services/) - 24/7 monitoring and management
- [Cybersecurity Assessments](https://petronellatech.com/cybersecurity-assessment/) - Comprehensive security audits
- [Network Security](https://petronellatech.com/cybersecurity/network-security/) - Firewall, IDS/IPS, segmentation
- [AI-Powered Security](https://petronellatech.com/ai/ai-services/) - Next-gen threat detection

**Petronella Technology Group** is a CMMC-RP certified cybersecurity firm in Raleigh, NC. [Contact us](https://petronellatech.com/contact-us/) or call (919) 348-4912.

## About Petronella Technology Group

This playbook is maintained by [Petronella Technology Group, Inc.](https://www.petronellatech.com/) -- a cybersecurity and IT services firm specializing in incident response, compliance (CMMC, HIPAA, SOC 2, NIST), and managed security for businesses across the United States.

- Website: [https://www.petronellatech.com](https://www.petronellatech.com/)
- Book a consultation: [https://book.petronella.ai](https://book.petronella.ai/)
- Phone: [(919) 348-4912](tel:9193484912)
- LinkedIn: [Petronella Technology Group](https://www.linkedin.com/company/petronella-computer-consultants-inc-)
