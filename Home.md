# SQLWinds

**SQL Server Security Assessment & Post-Exploitation Toolkit**

## Overview

SQLWinds is a comprehensive command-line tool designed for security professionals conducting authorized assessments of Microsoft SQL Server environments. This toolkit provides extensive capabilities for enumeration, exploitation, and lateral movement through SQL Server instances.

## 🚨 Legal Disclaimer

> **WARNING**: This tool is intended for **authorized security testing and educational purposes only**. Unauthorized use against systems without explicit permission is illegal.
> 
> **Developer**: Chokri Hammedi (blue0x1)  
> **Disclaimer**: The author assumes no liability for misuse of this software. Users are solely responsible for ensuring proper authorization before use.

## Quick Start

1. **Download** the latest release from the [Releases page](https://github.com/blue0x1/sqlwinds/releases)
2. **Extract** the ZIP file to your preferred directory
3. **Run** the tool from command line:
   ```bash
   SQLWinds.exe --server TARGET [--user USER --pass PASS | --integrated]
   ```

### Basic Examples

**SQL Authentication:**
```bash
SQLWinds.exe --server sql01.corp.local --user sa --pass 'Password123!'
```

**Windows Authentication:**
```bash
SQLWinds.exe --server 10.0.0.5\SQLEXPRESS --integrated
```

**Single Command Execution:**
```bash
SQLWinds.exe --server dc01.corp.com --integrated --run-cmd "SELECT @@version"
```

## Core Capabilities

- **🔐 Multiple Authentication Methods**: SQL, Windows Integrated, and Kerberos delegation
- **📊 Comprehensive Enumeration**: Server info, databases, users, permissions, and linked servers
- **⚡ Advanced Execution**: xp_cmdshell, OLE Automation, and fileless in-memory CLR loading
- **🕵️‍♂️ Lateral Movement**: SMB relay attacks, registry access, and linked server exploitation
- **📦 SCCM Integration**: Full SCCM database exploration and auditing
- **📁 Data Operations**: File upload/download and export to CSV/JSON formats

## Resources

- [GitHub Repository](https://github.com/blue0x1/sqlwinds)
- [Issue Tracker](https://github.com/blue0x1/sqlwinds/issues)
- [Releases](https://github.com/blue0x1/sqlwinds/releases)

---

*Last updated: 21/08/2025*
