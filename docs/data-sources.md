# Data Sources

Documentation of the sources, dates, and provenance of wordlist data in this repository.

## Overview

This repository aggregates password and username data from multiple sources, including security breaches, honeypot intelligence, default credential databases, and common password pattern research.

---

## Breach Data Sources

### Adobe Breach (2013)

**File**: `adobe_top100_password.txt`

**Incident Details**:
- **Date**: October 2013
- **Scope**: 153 million user accounts compromised
- **Data Exposed**: Usernames, encrypted passwords, password hints
- **Source**: Adobe security breach

**What We Include**:
- Top 100 most common passwords
- Frequency counts showing usage statistics
- Metadata about the breach

**Sample Statistics**:
```
1,911,938 users: 123456
446,162 users: 123456789
345,834 users: password
```

**Key Insights**:
- Shows real-world password selection patterns
- Demonstrates user preference for simple passwords
- Useful for password policy development
- Educational value for security awareness

**References**:
- [Adobe Security Breach (Wikipedia)](https://en.wikipedia.org/wiki/2013_Adobe_Systems_data_breach)
- Public security research publications

**Data Processing**:
- Sorted by frequency (most common first)
- Top 100 extracted from larger dataset
- Includes count metadata for research purposes

---

## Honeypot Intelligence

### SSH Honeypot Passwords (2015)

**File**: `ssh_passwd.txt`

**Collection Details**:
- **Date**: April 5, 2015
- **Method**: SSH honeypot deployment
- **Duration**: Extended collection period
- **Geographic Scope**: Global attackers

**What Is a Honeypot?**:
A honeypot is a security mechanism that deliberately exposes a vulnerable system to attract attackers. By logging all connection attempts, we can observe real-world attack patterns and collect the passwords attackers are trying.

**Data Characteristics**:
- Real passwords attempted by attackers
- Bot-driven attack patterns
- Geographic/cultural password variations
- Common automated attack lists
- Approximately 80,000 unique entries

**Attack Pattern Insights**:
- Most common attacker passwords
- Automated tool signatures
- Cultural password preferences
- Attack frequency patterns

**Value for Security Testing**:
- Represents real-world attacker mindset
- Optimized for actual attack scenarios
- Includes passwords attackers prioritize
- Reflects contemporary attack patterns (as of 2015)

**Limitations**:
- Data from 2015 (may not reflect current trends)
- Geographic bias based on honeypot location
- Limited to SSH protocol attacks
- Bot-heavy (may not represent human attackers)

**Ethical Collection**:
- Passive collection (attackers initiated contact)
- No user privacy violation (attackers, not users)
- Public security research purpose
- Standard honeypot methodology

---

## Default Credential Databases

### Router and IP Camera Defaults

**File**: `router_default_password.md`

**Source Categories**:

1. **IP Camera Manufacturers**:
   - Axis Communications
   - Hikvision
   - Dahua Technology
   - Vivotek
   - Foscam
   - Many others

2. **Router Manufacturers**:
   - Cisco Systems
   - TP-Link
   - D-Link
   - Netgear
   - Linksys
   - ASUS
   - Many others

3. **Network Equipment**:
   - Switches
   - Wireless Access Points
   - Network Attached Storage (NAS)
   - IoT Devices

**Data Collection Method**:
- Manufacturer documentation
- Product manuals
- Security research databases
- Community contributions
- Verified device testing

**Format**:
Structured table with:
- Manufacturer name
- Device model (where applicable)
- Default username
- Default password

**Why This Matters**:
- Many users never change default credentials
- IoT devices often ship with weak defaults
- Common security misconfiguration
- Critical for network security audits

**Update Frequency**:
- Requires periodic updates as manufacturers release new products
- Some entries may be outdated
- Users should verify against current documentation

**Security Implications**:
- Devices with unchanged defaults are trivially compromised
- Mass scanning for default credentials is common attack vector
- Essential for security posture assessment
- Demonstrates importance of configuration management

---

## Aggregated Password Lists

### General Password List

**File**: `passlist.txt`

**Sources** (Estimated):
- Multiple breach compilations
- Public password research
- Common password patterns
- Dictionary words with variations
- Keyboard patterns
- Sequential patterns

**Data Characteristics**:
- 1,300,000+ unique entries
- Multiple languages/character sets
- Pattern variations (1337speak, substitutions)
- Length range: 1-50+ characters
- Deduplicated

**Likely Sources Include**:
- RockYou breach (2009)
- LinkedIn breach (2012)
- Various other public breaches
- Security research projects
- Password pattern generators

**Processing Applied**:
- Deduplication
- Encoding normalization
- Whitespace trimming
- Case variations

**Limitations**:
- Exact source provenance unclear
- May contain duplicates across variations
- Sorting/ordering not documented
- Date of compilation unknown

---

### RDP-Specific Password List

**File**: `rdp_passlist.txt`

**Characteristics**:
- 209,000+ entries
- Optimized for Windows/RDP environments
- Corporate password patterns
- Windows password conventions

**Likely Sources**:
- Windows-focused breaches
- Corporate environment leaks
- RDP-specific attack research
- Pattern analysis of Windows passwords

**Optimization**:
- Prioritizes Windows-common passwords
- Includes corporate environment patterns
- Based on RDP attack success rates

---

### Compressed Archive

**File**: `pass_list.rar`

**Contents**: Unknown (requires extraction)
**Size**: 16 MB compressed
**Format**: RAR archive

**Likely Contents**:
- Additional password lists
- Categorized wordlists
- Specialized lists not in main files
- Historical breach data

**Note**: Requires extraction and analysis to fully document.

---

## Username Lists

### Common Usernames

**File**: `usernames.txt`

**Sources**:
- Common first names (US census data)
- Common last names (US census data)
- International name variations
- Corporate username patterns
- Service account names
- Common handles/nicknames

**Categories Included**:
- Personal names
- Corporate patterns (jsmith, john.smith)
- Administrative accounts (admin, administrator)
- Service accounts (backup, guest, test)
- Generic accounts (user, user1, user01)

**Size**: 86,000+ unique entries

**Geographic Scope**:
- Primarily English/Western names
- Some international variations
- US-centric naming conventions

**Use Cases**:
- Username enumeration
- Credential pair generation
- Active Directory testing
- Email address generation

---

## Tool State Files

### Hydra Restore File

**File**: `hydra.restore`

**Contents**:
- Saved Hydra session state
- Target IP: 222.31.76.240
- Protocol: SSH
- Attempted credentials
- Attack progress information

**Date**: Unknown (based on file metadata)

**Purpose**:
- Resume interrupted attacks
- Research actual attack methodology
- Study tool state structure
- Educational value

**Ethical Note**:
- Contains evidence of real attack attempts
- IP address may be historical target
- Included for research/educational purposes only
- Do not resume attacks without authorization

---

## Data Quality and Validation

### Quality Assurance

**Applied Processing**:
- Encoding validation (UTF-8 compatibility)
- Line ending normalization (Unix LF)
- Whitespace trimming
- Deduplication (most files)

**Known Limitations**:
- Some source dates are historical (2013-2015)
- Provenance of aggregated lists unclear
- Possible duplicates across files
- Geographic/cultural bias

### Recommendations for Users

1. **Verify Currency**:
   - Check if data is appropriate for current testing
   - Consider more recent breach compilations
   - Update default credential databases

2. **Combine Sources**:
   - Merge multiple lists for comprehensive coverage
   - Deduplicate combined lists
   - Prioritize by likelihood

3. **Customize for Target**:
   - Filter by length requirements
   - Apply target-specific patterns
   - Add organization-specific variations

4. **Maintain Compliance**:
   - Verify data usage is legal in your jurisdiction
   - Ensure proper authorization
   - Follow responsible disclosure practices

---

## Future Updates

### Recommended Additions

1. **More Recent Breach Data**:
   - Post-2015 breaches
   - Updated statistics
   - Current attack patterns

2. **Expanded Coverage**:
   - Additional services (Telnet, FTP, etc.)
   - International password patterns
   - Mobile device defaults

3. **Better Documentation**:
   - Precise source attribution
   - Collection dates for all files
   - Update history

4. **Metadata Files**:
   - JSON/YAML metadata for each list
   - Source URLs and references
   - Hash checksums for integrity

---

## Attribution and Credits

### General Credits

This repository aggregates data from:
- Public security research
- Security breach disclosures
- Honeypot research projects
- Manufacturer documentation
- Community contributions

### Ethical Considerations

All data in this repository is:
- Publicly available or ethically collected
- Used for defensive security purposes
- Intended for authorized testing only
- Educational and research-focused

### No Warranty

This data is provided "as is" without warranty. Users are responsible for:
- Verifying data accuracy
- Ensuring legal compliance
- Obtaining proper authorization
- Using data ethically and responsibly

---

Last Updated: 2025-11-16

**Note**: If you have additional information about the sources of any files in this repository, please contribute by updating this documentation.
