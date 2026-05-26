# O365 Permissions

## Overview

This document describes the permissions, roles, and configurations required for redinfra to interact with Microsoft 365 APIs for automated domain deployment (DKIM, user licenses, domain management).

---

## 1. App Registration (Entra ID)

Create an **App Registration** in Microsoft Entra ID:

```
portal.azure.com → Microsoft Entra ID → App registrations → New registration
```

| Parameter | Value |
|---|---|
| Name | `deploy-automation` (or any name) |
| Supported account types | *Accounts in this organizational directory only* |
| Redirect URI | None (daemon/service app) |

Then generate a **Client Secret**:
```
Certificates & secrets → New client secret → copy the value immediately
```

---

## 2. API Permissions

### Microsoft Graph

| Permission | Type | Description | Admin consent |
|---|---|---|---|
| `Domain.ReadWrite.All` | Application | Read and write domains | ✅ Required |
| `Organization.ReadWrite.All` | Application | Read and write organization information | ✅ Required |
| `RoleManagement.Read.All` | Application | Read role management data for all RBAC providers | ✅ Required |
| `User.ReadWrite.All` | Application | Read and write all users' full profiles | ✅ Required |
| `User.Read` | Delegated | Sign in and read user profile | — |

### Office 365 Exchange Online

| Permission | Type | Description | Admin consent |
|---|---|---|---|
| `Exchange.ManageAsApp` | Application | Manage Exchange as Application | ✅ Required |

> ⚠️ To add **Office 365 Exchange Online**: `Add a permission → APIs my organization uses → search "Office 365 Exchange Online"` (not under "Microsoft APIs").

> ⚠️ Click **"Grant admin consent for [tenant]"** after adding permissions. All Application permissions must show ✅ **Granted** status.

---

## 3. Entra ID Role Assignments

API permissions alone are not sufficient for Exchange Online. The app's **Service Principal** must also be assigned the following role directly in Entra ID:

| Role | Required for |
|---|---|
| **Exchange Administrator** | Calling Exchange Online cmdlets via REST API (`Get-DkimSigningConfig`, `New-DkimSigningConfig`, `Set-DkimSigningConfig`, etc.) |

Assignment path:
```
Entra ID → Roles and administrators → Exchange Administrator
→ + Add assignments → switch filter to "Enterprise applications" → [your app name]
```

> ⚠️ In the assignment picker, switch the member type filter from **"Users"** to **"Enterprise applications"** — apps are not shown by default.

