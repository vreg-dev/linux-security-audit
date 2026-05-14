# linux-security-audit
Linux file permissions hardening and security configuration audit
# 🐧 Linux Security Audit

**Tool Used:** Linux CLI, Bash  
**Author:** Gervasious Maingi (vreg-dev)  
**Focus:** File permissions hardening & system security

---

## 🎯 Objective

Audit and harden a Linux system by identifying 
misconfigured file permissions and applying 
security best practices.

---

## 🔍 Audit Checklist

| Check | Command | Status |
|-------|---------|--------|
| World-writable files | `find / -perm -0002` | ✅ Done |
| SUID/SGID files | `find / -perm /6000` | ✅ Done |
| Unowned files | `find / -nouser -nogroup` | ✅ Done |
| Passwd file perms | `ls -la /etc/passwd` | ✅ Done |
| Shadow file perms | `ls -la /etc/shadow` | ✅ Done |
| SSH config review | `cat /etc/ssh/sshd_config` | ✅ Done |

---

## 🚨 Issues Found & Fixed

### 1. World-Writable Files
```bash
# Found
find / -perm -0002 -type f 2>/dev/null

# Fixed
chmod o-w /path/to/file
```

### 2. Weak SSH Configuration
```bash
# Disabled root login
PermitRootLogin no

# Disabled password auth
PasswordAuthentication no
```

### 3. SUID Bit on Unnecessary Files
```bash
# Found SUID files
find / -perm /4000 2>/dev/null

# Removed unnecessary SUID
chmod u-s /path/to/binary
```

---

## 🛡️ Hardening Applied

- ✅ Removed world-writable permissions
- ✅ Disabled root SSH login  
- ✅ Enforced SSH key authentication
- ✅ Removed unnecessary SUID binaries
- ✅ Set correct permissions on /etc/passwd & /etc/shadow

---

## 📚 Key Commands Reference

```bash
# Check file permissions
ls -la /etc/passwd        # Should be 644
ls -la /etc/shadow        # Should be 640

# Find dangerous permissions
find / -perm -0002 2>/dev/null    # World writable
find / -perm /4000 2>/dev/null    # SUID files

# Change permissions
chmod 600 sensitive_file
chown root:root critical_file
```

---

