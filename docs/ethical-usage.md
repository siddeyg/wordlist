# Ethical Usage Guidelines

Legal and ethical considerations for using these wordlists.

## ⚠️ Important Legal Notice

**This repository contains tools intended for authorized security testing only.**

Unauthorized access to computer systems is illegal in most jurisdictions. Users of these wordlists must ensure they have proper authorization before conducting any security testing.

---

## Legal Framework

### United States

**Computer Fraud and Abuse Act (CFAA)**:
- Prohibits unauthorized access to computer systems
- Applies to systems affecting interstate commerce
- Violations can result in criminal prosecution
- Civil liability may also apply

**Authorized Testing**:
- Written permission from system owner required
- Scope of testing must be clearly defined
- Penetration testing agreements must be in place

**Penalties**:
- First offense: Up to 5 years imprisonment
- Repeat offenses: Up to 10 years imprisonment
- Fines and civil damages may apply

### European Union

**Computer Misuse Act (UK)** and similar laws:
- Unauthorized access is criminal offense
- Unauthorized modification is criminal offense
- Must have explicit authorization

**GDPR Considerations**:
- Password data may constitute personal information
- Proper data handling procedures required
- Privacy impact assessments may be needed

### International

Most countries have similar computer crime laws:
- Australia: Cybercrime Act
- Canada: Criminal Code (Part X)
- Germany: StGB § 202a-c
- Many others

**Always consult local laws before conducting security testing.**

---

## Authorized Use Cases

### ✅ Legitimate Uses

1. **Authorized Penetration Testing**
   - Written permission from system owner
   - Defined scope and rules of engagement
   - Professional pentesting engagements
   - Formal testing agreements in place

2. **Security Research**
   - Academic research with ethical approval
   - Controlled laboratory environments
   - Your own systems and infrastructure
   - Authorized corporate security assessments

3. **Educational Purposes**
   - Cybersecurity training courses
   - University security curriculum
   - Certification exam preparation (CEH, OSCP, etc.)
   - Personal learning on owned systems

4. **CTF Competitions**
   - Capture The Flag events
   - Security competitions
   - Authorized challenge environments
   - Skill development exercises

5. **Defensive Security**
   - Password policy assessment
   - Security awareness training
   - Credential strength analysis
   - Defensive tool development

6. **Bug Bounty Programs**
   - Within published program scope
   - Following program rules
   - Responsible disclosure practices
   - Platform-authorized testing

---

## ❌ Prohibited Uses

### Illegal Activities

1. **Unauthorized Access Attempts**
   - Testing systems without permission
   - Attacking production systems
   - Credential stuffing attacks
   - Account takeover attempts

2. **Malicious Activities**
   - Data theft
   - System disruption
   - Ransomware deployment
   - Unauthorized surveillance

3. **Privacy Violations**
   - Unauthorized monitoring
   - Personal data theft
   - Identity theft
   - Stalking or harassment

4. **Commercial Harm**
   - Competitive espionage
   - Business disruption
   - Intellectual property theft
   - Service degradation

---

## Best Practices

### 1. Obtain Proper Authorization

**Written Permission**:
```
Before conducting any testing:
✓ Get written authorization from system owner
✓ Define scope of testing clearly
✓ Establish rules of engagement
✓ Document authorized target systems
✓ Set testing time windows
✓ Define emergency contact procedures
```

**Scope Definition**:
- Which systems can be tested
- What techniques are permitted
- Time windows for testing
- Prohibited actions
- Data handling requirements
- Reporting procedures

### 2. Maintain Professional Ethics

**Code of Conduct**:
- Respect privacy and confidentiality
- Minimize impact on production systems
- Report vulnerabilities responsibly
- Protect discovered data
- Maintain client trust
- Follow industry standards

**Professional Certifications** emphasizing ethics:
- CISSP (Certified Information Systems Security Professional)
- CEH (Certified Ethical Hacker)
- OSCP (Offensive Security Certified Professional)
- GPEN (GIAC Penetration Tester)

### 3. Practice Responsible Disclosure

**Vulnerability Disclosure Process**:

1. **Discovery**: Find security issue during authorized testing
2. **Documentation**: Record details, steps to reproduce
3. **Notification**: Contact vendor/organization privately
4. **Collaboration**: Work with them on fix
5. **Validation**: Verify patch effectiveness
6. **Public Disclosure**: Only after patch available and reasonable time

**Responsible Disclosure Timeline**:
- Day 0: Discover and document vulnerability
- Day 1-7: Notify vendor privately
- Day 7-90: Allow time for vendor to develop fix
- Day 90+: Coordinate public disclosure
- Never: Disclose actively exploited vulnerabilities with no fix

### 4. Protect Sensitive Data

**Data Handling**:
- Encrypt discovered credentials
- Delete data after testing completes
- Don't share credentials publicly
- Follow data protection regulations
- Secure testing infrastructure
- Use secure communication channels

**Credential Management**:
```
✓ Store discovered credentials securely
✓ Encrypt credential databases
✓ Use secure password managers
✓ Delete after engagement ends
✓ Never commit credentials to git
✓ Follow client data retention policies
```

### 5. Minimize Impact

**Testing Considerations**:
- Use rate limiting to avoid service disruption
- Test during approved time windows
- Avoid destructive testing without approval
- Monitor system impact
- Have rollback procedures
- Maintain communication with client

**Rate Limiting Examples**:
```bash
# Good: Controlled, rate-limited testing
hydra -L users.txt -P pass.txt -t 4 -W 30 ssh://target

# Bad: Aggressive testing that may cause issues
hydra -L users.txt -P pass.txt -t 64 ssh://target
```

---

## Security Testing Agreement Template

### Recommended Agreement Elements

```
SECURITY TESTING AGREEMENT

Client: [Organization Name]
Tester: [Your Name/Company]
Date: [Date]

1. SCOPE
   - Authorized Systems: [List specific IP addresses, domains, etc.]
   - Testing Methods: [Password testing, vulnerability scanning, etc.]
   - Prohibited Actions: [DoS, data modification, etc.]

2. TIMELINE
   - Start Date: [Date]
   - End Date: [Date]
   - Testing Windows: [Specific times if applicable]

3. AUTHORIZATION
   [Client] authorizes [Tester] to conduct security testing
   on the systems specified in Section 1.

4. CONFIDENTIALITY
   - All findings remain confidential
   - Data discovered will be protected
   - Reports provided only to authorized parties

5. LIMITATIONS OF LIABILITY
   [Standard liability clauses]

6. REPORTING
   - Preliminary findings: [Timeline]
   - Final report: [Timeline]
   - Critical issues: Immediate notification

Signatures:
_________________                    _________________
Client Representative                Tester
Date: __________                     Date: __________
```

---

## Educational and Training Use

### Appropriate Educational Contexts

**Classroom Settings**:
- Isolated lab environments
- Virtual machines not connected to production
- Clear ethical guidelines for students
- Supervised hands-on exercises
- Academic integrity policies

**Self-Study**:
- Personal test systems only
- Virtual lab environments
- Cloud-based practice ranges
- CTF platforms (HackTheBox, TryHackMe, etc.)
- Intentionally vulnerable applications

**Recommended Practice Platforms**:
- HackTheBox
- TryHackMe
- PentesterLab
- VulnHub
- DVWA (Damn Vulnerable Web Application)
- Metasploitable
- WebGoat

---

## Incident Response

### If You Discover Real Vulnerabilities

**Immediate Actions**:
1. Stop testing if you've exceeded scope
2. Document the vulnerability carefully
3. Do not exploit further
4. Notify appropriate parties immediately
5. Secure any discovered data
6. Follow responsible disclosure process

**Critical Vulnerabilities**:
- Active exploitation detected
- Data breach in progress
- Public-facing critical systems
- Immediate risk to users

→ Contact vendor/organization immediately via security contact

**Finding Security Contacts**:
- security@company.com
- Check security.txt file (RFC 9116)
- Bug bounty program contacts
- CERT/CC coordination
- Product security teams

---

## Compliance and Regulations

### Industry Standards

**PCI DSS** (Payment Card Industry):
- Penetration testing required annually
- Must use qualified tester
- Scope covers cardholder data environment

**HIPAA** (Healthcare):
- Security risk assessments required
- Password testing for access controls
- Must protect patient data

**SOC 2**:
- Security testing for service providers
- Control effectiveness testing
- Independent assessor requirements

**ISO 27001**:
- Security testing as part of ISMS
- Regular security assessments
- Risk management framework

### Contractual Obligations

**Third-Party Testing**:
- Review contracts before testing third-party systems
- Many SaaS providers prohibit independent testing
- Check Terms of Service
- Request permission or use sanctioned testers

**Cloud Environments**:
- AWS: Penetration testing policy (some tests allowed without approval)
- Azure: Advanced notice required
- GCP: Testing policy varies by service
- Always check current cloud provider policies

---

## Resources

### Professional Organizations

- **OWASP** (Open Web Application Security Project)
- **ISC²** (International Information System Security Certification Consortium)
- **(ISA)² (Information Systems Audit and Control Association)**
- **SANS Institute**
- **ISSA** (Information Systems Security Association)

### Ethics Guidelines

- **ACM Code of Ethics and Professional Conduct**
- **EC-Council Code of Ethics**
- **SANS Institute Code of Ethics**
- **ISC² Code of Ethics**

### Legal Resources

- **EFF** (Electronic Frontier Foundation)
- **Legal guidance from cybersecurity attorneys**
- **Local bar associations with tech law specialties**

---

## Summary

### Key Principles

1. **Authorization First**: Never test without permission
2. **Minimize Harm**: Avoid disruption and damage
3. **Protect Privacy**: Secure discovered data
4. **Disclose Responsibly**: Work with vendors on fixes
5. **Follow the Law**: Comply with all applicable regulations
6. **Maintain Ethics**: Professional conduct always

### Remember

> "With great power comes great responsibility"

These wordlists are powerful tools that can identify security weaknesses. Use them to improve security, not to cause harm.

**When in doubt, ask for permission. Always err on the side of caution and legality.**

---

## Disclaimer

This document provides general guidance and is not legal advice. Consult with qualified legal counsel regarding specific situations and compliance with applicable laws in your jurisdiction.

The maintainers of this repository are not responsible for misuse of these wordlists or any legal consequences resulting from unauthorized or illegal activities.

---

Last Updated: 2025-11-16

**Stay ethical. Stay legal. Stay professional.**
