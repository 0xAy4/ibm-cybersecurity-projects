# Capstone 01 — Evaluating an Organization's Data Security Posture

**Course:** Cybersecurity Fundamentals
**Date:** March 9, 2026  

---
## Scenario Summary
Cedarville Family Health is a small healthcare clinic in Rhode Island 
that has been serving the community for over four decades. The clinic 
was advised by their attorney to hire a security professional to evaluate 
their overall data security posture.

The clinic stores patient records including prescriptions and vitals on 
a single unencrypted computer, which is also used for online orders. 
The office manager exports data daily to an unencrypted portable hard 
drive stored in her personal purse. No encryption nor access controls were in place.

---

## HIPAA Compliance Gaps Identified

### Administrative
- Improper policy enforcement
- Inadequate password mmanagement
- Risk management does not exist 
- No proper awarness of risk analysis or any risk related topics
- Inadequate access controls
- No formal incident response plan

### Physical
- No mention of physical security measures
- One computer in the main lobby of the clinic where all sensitive data is stored with no restrictions & is used for online orders

### Technical
- Lack of encryption
- Improper backup methods 
- Lack of proper configuration of firewalls or any form of protection from the internet
- No audit logs or access tracking
---

## Risks Identified

### Internal Risks
- Theft or loss of the hard drive
- Unauthorized access by former employees 
- Inadequate password management practices

### External Risks
- Phishing attacks
- Hacking through unsecured network connections 
- Ransomware attacks via malicious software.

---

## Recommendations

**Technical:**
- Implement full disk encryption on all devices and backups
- Use public key encryption for data transmitted over the internet
- Set up access controls and user authentication
- Enable audit logging

**Physical:**
- Store the backup hard drive in a secure locked location, not a personal purse
- Restrict physical access to the computer holding patient data

**Administrative:**
- Enforce existing policies properly
- Implement a formal risk management process
- Revoke access for former employees immediately
- Regular security training for all staff
- Develop an incident response plan

**Backup:**
- Assign backup responsibility to IT support
- Implement daily incremental backups of all electronic data
- Store backups securely and encrypted


---

## Key Takeaways

- Compliance frameworks like HIPAA exist to protect people, not just 
  to create paperwork. When organizations ignore them, real people 
  get hurt.

- No risk should be dismissed as "too rare to happen." Low probability 
  risks with high impact must still be addressed, especially in 
  healthcare where patient trust is everything.

- Having a policy on paper means nothing without the technical controls 
  to enforce it. Security requires both.

- A single point of failure: one computer, one unencrypted drive;
  can expose an entire organization. Defense in depth matters even 
  for small clinics.