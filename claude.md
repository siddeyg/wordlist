# Wordlist Repository Analysis

**Analysis Date**: 2025-11-16
**Branch**: claude/analyze-codebase-01AjL2iPbrZKKWyKhAXwJ5St
**Analyzer**: Claude (Sonnet 4.5)

## Executive Summary

This is a professional-grade penetration testing wordlist repository containing **1.6M+ password/username entries** from various sources including breach data, honeypot intelligence, and default device credentials. The repository is organized by attack vector (RDP, SSH, routers) for efficient security testing workflows.

## Repository Statistics

- **Total Files**: 9
- **Total Size**: ~30 MB (uncompressed)
- **Password Entries**: 1,600,000+
- **Username Entries**: 86,000+
- **Organization**: Flat structure, service-specific files

## File Inventory

| File | Size | Lines | Type | Purpose |
|------|------|-------|------|---------|
| `passlist.txt` | 11.4 MB | 1.3M | Password List | General-purpose password wordlist |
| `usernames.txt` | 832 KB | 86K | Username List | Common username enumeration |
| `rdp_passlist.txt` | 1.7 MB | 209K | Password List | RDP-specific passwords |
| `ssh_passwd.txt` | 760 KB | 80K | Password List | SSH honeypot captured passwords (2015) |
| `adobe_top100_password.txt` | 6.8 KB | 119 | Breach Data | Adobe 2013 breach top 100 with counts |
| `router_default_password.md` | 74 KB | - | Credentials DB | Default router/IP camera credentials |
| `pass_list.rar` | 16 MB | - | Archive | Additional compressed wordlists |
| `hydra.restore` | 767 KB | - | Tool State | Hydra brute-force session state |
| `README.md` | 1.8 KB | - | Documentation | Repository description |

## Organization by Attack Vector

```
Wordlist Repository
├── RDP Attacks        → rdp_passlist.txt
├── SSH Attacks        → ssh_passwd.txt
├── Router/IoT Access  → router_default_password.md
├── General Cracking   → passlist.txt, pass_list.rar
├── Username Enum      → usernames.txt
└── Breach Analysis    → adobe_top100_password.txt
```

## Data Sources

1. **SSH Honeypot Data** (2015-04-05)
   - Real password attempts captured from honeypot systems
   - 80,000 unique SSH password attempts
   - Source: `ssh_passwd.txt`

2. **Adobe Breach Data** (2013)
   - Top 100 passwords from Adobe security incident
   - Includes frequency counts showing popularity
   - Source: `adobe_top100_password.txt`

3. **Default Credentials Database**
   - IP camera manufacturers (Axis, Hikvision, Dahua)
   - Router manufacturers (Cisco, TP-Link, D-Link, etc.)
   - Network device defaults
   - Source: `router_default_password.md`

4. **Common Password Patterns**
   - Aggregated from multiple sources
   - General-purpose brute-force lists
   - Service-specific optimized lists

5. **Real-World Attack Data**
   - Hydra tool session with actual IP targets
   - Captured credentials from active attacks
   - Source: `hydra.restore`

## Security Context

### Intended Use Cases
- Authorized penetration testing
- Security auditing and assessment
- Password policy strength analysis
- Authentication mechanism testing
- Security research and education
- CTF competitions

### Ethical Considerations
- Repository contains real breach data
- Includes actual attack intelligence
- Must be used only in authorized contexts
- Not for malicious unauthorized access

## Git History

```
318c1ed - the default username and password of all kinds of routers
99650a9 - add adobe top100 password with the counts
b17800e - update readme
2171d81 - common wordlists
```

## Key Findings

1. **Scale**: One of the larger wordlist collections with 1.6M+ entries
2. **Specialization**: Service-specific lists optimize attack efficiency
3. **Real-World Data**: Contains actual honeypot and breach intelligence
4. **Tool Integration**: Includes Hydra state showing practical usage
5. **Default Credentials**: Comprehensive router/IoT device database
6. **Flat Structure**: Simple organization for easy tool integration

## Recommendations

1. **Add Documentation**
   - Create detailed usage guides
   - Document data sources and dates
   - Add legal/ethical usage warnings

2. **Improve Organization**
   - Consider subdirectories by category
   - Add checksums for file integrity
   - Create metadata files for each wordlist

3. **Expand Coverage**
   - Add more recent breach data
   - Include additional services (FTP, Telnet)
   - Add international password patterns

4. **Tool Integration**
   - Add example commands for common tools
   - Create automation scripts
   - Add format conversion utilities

## Technical Details

- **Format**: Plain text, one entry per line
- **Encoding**: ASCII/UTF-8
- **Line Endings**: Unix (LF)
- **Compression**: RAR archive for additional lists
- **Binary Files**: Hydra restore state file

## Conclusion

This is a well-curated, professional wordlist collection suitable for security testing professionals. The service-specific organization and inclusion of real-world breach/honeypot data make it particularly valuable for penetration testing engagements. The repository would benefit from additional documentation and organizational improvements, but is currently functional and comprehensive for its intended purpose.

---

**Next Steps**: See `docs/` directory for detailed documentation on each file and usage examples.
