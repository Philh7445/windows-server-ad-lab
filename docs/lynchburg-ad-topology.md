# Lynchburg HQ: Active Directory lab topology

> **Design blueprint · December 8, 2026.** This is a fictional company in an isolated learning lab. DC1 is built. A test user and Windows client VM have been reported; the client’s domain membership, standard-user sign-in, permissions, and migration have not been verified. Everything marked planned below is a target, not a completed result.

## 1. Network and servers

```mermaid
flowchart TB
    subgraph HQ["Lynchburg HQ • fictional single site • adlab.test"]
        subgraph LAB["VMware VMnet1 • Host-only • no route to home or work LAN"]
            CLIENT["Windows client VM<br/>Domain join and user sign-in: verify"]
            DC["DC1 • Windows Server 2022<br/>AD DS + DNS • installed"]
            FS["FS1 • Windows Server 2022<br/>Member file server • planned"]
            CLIENT -->|"AD sign-in and DNS"| DC
            CLIENT -->|"SMB file access"| FS
            FS -->|"Domain membership and DNS"| DC
        end
        FS --- DATA["Six private shares + CompanyDocs • planned"]
        CLIENT -.-> PRINT["HQ printer queue • planned<br/>Print for staff; queue admin by delegation"]
    end
    classDef live fill:#dcfce7,stroke:#15803d,color:#052e16
    classDef check fill:#fef3c7,stroke:#b45309,color:#451a03
    classDef planned fill:#e0f2fe,stroke:#0369a1,color:#082f49
    class DC live
    class CLIENT check
    class FS,DATA,PRINT planned
```

Use the existing `adlab.test` domain (NetBIOS `ADLAB`). Keep guests on the same host-only network, point domain members to DC1 for DNS, and check addresses against VMware before assigning any. The fictional city is a label, not a reason to create another domain or AD site. FS1 is a separate member server so DC1 stays focused on identity/DNS. The printer is a later lab queue, not a real company printer or a role to install on DC1.

## 2. Departments and resources

| Department | Global security group | Planned local SMB share | Default access |
| --- | --- | --- | --- |
| IT | `GG_IT` | `IT` | IT staff: Modify |
| Cybersecurity | `GG_Cybersecurity` | `Cybersecurity` | Cybersecurity staff: Modify |
| Human Resources | `GG_HR` | `HR` | HR staff: Modify |
| Accounting | `GG_Accounting` | `Accounting` | Accounting staff: Modify |
| Sales | `GG_Sales` | `Sales` | Sales staff: Modify |
| Management | `GG_Management` | `Management` | Management staff: Modify |

- **Each department share is private by default.** Being in IT, Cybersecurity, or Management does not give a staff account access to HR or Accounting. Keep the separate, limited administrator accounts needed to operate the server.
- **`CompanyDocs`:** All six departments can read; designated publishers can modify. Cross-department read access to a private share is an explicit exception, not a default. The Accounting example gives a selected reviewer read-only access without putting the reviewer in `GG_Accounting`.
- **HQ printer:** The six staff groups can submit print jobs. Delegate **Manage Documents** or **Manage Printer** separately only if needed; printer permissions aren’t folder Read/Write permissions.
- **Directory layout:** Under a lab OU, use `People` (six department OUs), `Groups` (department and resource security groups), `Workstations`, and `Member Servers`. Leave DC1 in the built-in `Domain Controllers` OU. OUs organize objects and can scope Group Policy; security groups grant access to resources.

## 3. Follow one permission from account to folder

```mermaid
flowchart LR
    U["Accounting staff test user"] --> G["GG_Accounting<br/>Global role group"]
    G --> M["DL_Accounting_Modify<br/>Domain local access group"]
    M -->|"SMB Change + NTFS Modify"| D["FS1 • Accounting share"]
    V["Selected reviewer test user"] --> R["GG_Accounting_Reviewers<br/>Global role group"]
    R --> L["DL_Accounting_Read<br/>Domain local access group"]
    L -->|"SMB Read + NTFS Read"| D
    T["IT staff test user"] -. "No grant" .-> N["Accounting access denied"]
```

That is **AGDLP**: Accounts → Global groups → Domain Local groups → Permissions. Give the resource groups access on both the SMB share and the NTFS folder. Verify actual access over the network, since both layers apply. Use a lack of a grant for the normal blocked case; a blanket Deny can also block a user who legitimately belongs to more than one group.

## 4. Build order and pass criteria

1. **Verify the existing client.** Check that it belongs to `adlab.test` and that the standard test user can sign in. If it isn’t joined, verify DC1’s current IPv4 and directly check the A and DC-locator SRV records before joining. Keep the prior DNS checks open until observed.
2. **Start with Accounting only.** Create the planned member file server and a share containing dummy files. Create the role and access groups, then test from the Windows client with standard users. Sign out and back in after each group membership change.
3. **Record results before cloning the pattern.** Over `\\FS1\Accounting`, confirm that an Accounting user can open and change a dummy file, a reviewer can open it but cannot change or create files, and an IT-only user cannot open the share. Record date and what was actually observed. Repeat for five more departments, then CompanyDocs and printing.
4. **Rehearse two migrations later.** Add a separate Windows Server 2025 DC to validate directory replication, DNS, and client authentication before removing the earlier DC. A new DC does not move FS1 data or shares. Rehearse copying the files and preserving SMB/NTFS permissions to a replacement file server separately, and re-run the same three tests before cutover.

### References

- [Microsoft: Active Directory security groups and scopes](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups)
- [Microsoft: Adding newer domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/upgrade-domain-controllers)
- [Microsoft: File, share, and security migration](https://learn.microsoft.com/en-us/windows-server/storage/storage-migration-service/overview)
