# File Descriptions

Detailed descriptions of each file in the wordlist repository.

## Password Lists

### passlist.txt

**Size**: 11.4 MB
**Lines**: 1,300,000+
**Format**: Plain text, one password per line
**Purpose**: General-purpose password wordlist for brute-force attacks

**Content Characteristics**:
- Common passwords across multiple breaches
- Password patterns and variations
- Dictionary words with number/symbol substitutions
- Sequential and keyboard patterns
- International passwords

**Use Cases**:
- General password cracking
- Password policy testing
- Authentication security audits
- Default credential testing

**Example Entries**:
```
123456
password
12345678
qwerty
abc123
```

---

### rdp_passlist.txt

**Size**: 1.7 MB
**Lines**: 209,000+
**Format**: Plain text, one password per line
**Purpose**: RDP (Remote Desktop Protocol) specific password list

**Content Characteristics**:
- Passwords commonly used for Windows RDP access
- Corporate environment common passwords
- Simple numeric and alphabetic patterns
- Windows-specific password conventions

**Use Cases**:
- RDP brute-force testing
- Windows server security audits
- Remote access penetration testing
- Corporate network assessments

**Example Entries**:
```
123456
12345
password
iloveyou
princess
```

**Tool Compatibility**: Hydra, Medusa, Crowbar, RDPassSpray

---

### ssh_passwd.txt

**Size**: 760 KB
**Lines**: 80,000+
**Format**: Plain text, one password per line
**Date**: 2015-04-05
**Purpose**: SSH passwords captured from honeypot systems

**Content Characteristics**:
- Real-world SSH password attempts
- Attacker-favored passwords
- Geographic/cultural password patterns
- Bot-driven attack patterns

**Data Source**: SSH honeypot captured data from actual attack attempts

**Use Cases**:
- SSH brute-force testing
- Linux server security audits
- Honeypot intelligence analysis
- Attack pattern research

**Tool Compatibility**: Hydra, Medusa, Patator, Ncrack

**Historical Context**: This list represents actual passwords attempted against SSH honeypots in early 2015, providing insight into real-world attacker behavior.

---

### adobe_top100_password.txt

**Size**: 6.8 KB
**Lines**: 119
**Format**: Plain text with frequency counts
**Date**: 2013 Adobe Breach
**Purpose**: Most common passwords from Adobe security incident

**Content Characteristics**:
- Top 100 passwords from Adobe breach
- Sorted by frequency/popularity
- Includes attempt counts
- Metadata about the breach

**File Structure**:
```
# Count | Password
1911938 | 123456
446162  | 123456789
345834  | password
...
```

**Use Cases**:
- Password popularity analysis
- Security awareness training
- Password policy development
- Common password baseline testing

**Historical Significance**: The 2013 Adobe breach exposed millions of user credentials. This file represents the most frequently used passwords, demonstrating common user password choices.

---

### pass_list.rar

**Size**: 16 MB
**Format**: RAR archive (Win32)
**Compression**: RAR
**Purpose**: Compressed archive containing additional wordlists

**Contents**: Additional password lists (requires extraction)

**Extraction**:
```bash
unrar x pass_list.rar
```

**Use Cases**:
- Access to additional wordlists
- Larger password collections
- Specialized or categorized lists

---

## Username Lists

### usernames.txt

**Size**: 832 KB
**Lines**: 86,000+
**Format**: Plain text, one username per line
**Purpose**: Common username enumeration for credential testing

**Content Characteristics**:
- Common first names
- Common last names
- Corporate username patterns
- Service account names
- Administrative account variations

**Example Entries**:
```
3d
a
a1
aa
aaberg
aachen
aadams
admin
administrator
```

**Use Cases**:
- Username enumeration
- Credential stuffing attacks
- User account discovery
- Active Directory enumeration
- Email address generation

**Tool Compatibility**: Can be combined with any password list for credential pair testing

---

## Credential Databases

### router_default_password.md

**Size**: 74 KB
**Format**: Markdown/HTML formatted table
**Purpose**: Default credentials for routers and IP cameras

**Content Coverage**:
- IP camera manufacturers (Axis, Hikvision, Dahua, etc.)
- Router manufacturers (Cisco, TP-Link, D-Link, Netgear, etc.)
- Network device vendors
- IoT device defaults
- Multiple models per manufacturer

**Table Structure**:
| Manufacturer | Model | Username | Password |
|--------------|-------|----------|----------|
| Cisco | Multiple | admin | admin |
| TP-Link | TL-WR841N | admin | admin |

**Use Cases**:
- IoT device security testing
- Network infrastructure audits
- Default credential scanning
- Device discovery and inventory
- Security posture assessment

**Note**: Many devices ship with these default credentials. This database is invaluable for identifying unchanged default passwords in production environments.

---

## Tool Files

### hydra.restore

**Size**: 767 KB
**Format**: Binary state file
**Purpose**: Hydra brute-force tool session state

**Contents**:
- Saved Hydra attack session
- Target IP addresses (e.g., 222.31.76.240)
- Attempted credential pairs
- Attack progress state
- SSH protocol attack data

**Use Cases**:
- Resume interrupted Hydra sessions
- Analyze attack patterns
- Study tool state structure
- Attack methodology research

**Restoration**:
```bash
hydra -R hydra.restore
```

**Security Note**: Contains evidence of actual attack attempts against real IP addresses. For research purposes only.

---

## Documentation Files

### README.md

**Size**: 1.8 KB
**Format**: Markdown
**Purpose**: Repository description and overview

**Contents**:
- Repository purpose statement
- Brief file descriptions
- Basic usage information
- Context and scope

---

## File Format Standards

All text-based wordlists follow these conventions:

- **Encoding**: ASCII/UTF-8
- **Line Endings**: Unix (LF)
- **Format**: One entry per line
- **Sorting**: Varies by file (some sorted, some frequency-based)
- **Duplicates**: Most files are deduplicated
- **Whitespace**: Trimmed (no leading/trailing spaces)

## Integration Notes

These files are designed to work with standard security testing tools:

- **Hydra**: All password/username lists compatible
- **Medusa**: All password/username lists compatible
- **John the Ripper**: Password lists compatible with wordlist mode
- **Hashcat**: Can be used as dictionary input
- **Burp Suite**: Import as custom wordlists for Intruder
- **Metasploit**: Compatible with auxiliary modules
- **Nmap**: Use with brute-force NSE scripts

---

Last Updated: 2025-11-16
