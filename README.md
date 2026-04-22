# ThaplaCloud Azure RBAC — Infrastructure as Code

## Architecture
- Resource Group: ThaplaCloud-RG (East US)
- Storage Account: thaplastore24991

## Role Matrix
| Group | Role | Create | Delete | Delete Storage | Read Logs |
|-------|------|--------|--------|----------------|-----------|
| App-Developers-Group | ThaplaCloud Blob Manager | ✅ | ❌ | ❌ | ✅ |
| Security-Auditors-Group | ThaplaCloud Auditor | ❌ | ❌ | ❌ | ✅ |
| Database-Admins-Group | Contributor (RG-scoped) | ✅ | ✅ | ✅ | ✅ |
| CI/CD Pipeline (SP) | Contributor (RG-scoped) | ✅ | ✅ | ✅ | ❌ |

## Business Value
- Least Privilege: No user has more access than their job requires
- Audit Trail: Every permission change tracked in Git history
- Blast Radius Control: RG-scoped roles, departments fully isolated
