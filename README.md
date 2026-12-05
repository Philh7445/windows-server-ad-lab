# Windows Server & Active Directory Lab

A hands-on Windows administration lab built in VMware Workstation Pro. I’m using it to practice setting up a server, supporting domain users, and rehearsing migrations with a rollback plan. It runs on a host-only virtual network, separate from production systems.

**Checkpoint, December 4, 2026:** Windows Server 2022 is installed, updated, and booting as **DC1**. I verified its host-only IPv4 settings and made a pre-Active Directory snapshot. Installing or verifying the AD DS role is the next checkpoint. A domain, a joined client, and migrations are not yet complete.

## Lab configuration

| Component | Configuration |
| --- | --- |
| Host | Windows PC with 16 GB RAM; run only the guests needed for each exercise |
| Hypervisor | VMware Workstation Pro 26H1u1 |
| VMware guest type | Windows Server 2022 |
| Guest OS | Windows Server 2022 Standard Evaluation (Desktop Experience) |
| VM resources | 2 vCPUs, 4 GB RAM, 60 GB growable split virtual disk |
| Networking | Temporary NAT for updates, then host-only VMnet1 for the lab |
| Guest hostname | DC1, set inside Windows and verified after restart |

## 1. Install and boot the server

1. Download the bootable ISO from the [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022). The separate Languages and Optional Features image is not the installer.
2. Create a VM and select **Windows Server 2022** as its guest type. Allocate the CPU, RAM, and disk shown above. Attach the ISO to the virtual CD/DVD and make sure it is connected at power on.
3. Boot the ISO. If the VM falls through to EFI network boot, use **VM → Power → Power On to Firmware**, select **EFI VMware Virtual SATA CDROM**, and press a key promptly at the boot prompt.
4. Choose **Standard Evaluation (Desktop Experience)** and **Custom**, targeting the new virtual disk only. After setup, sign in with the built-in local Administrator account. Use a unique lab-only password and store it privately.
5. Check that Server Manager opens. To verify the evaluation status, run **slmgr /xpr**.

### What went wrong and what fixed it

| Symptom | Fix or decision |
| --- | --- |
| VMware asked for a TPM | The wizard was set to a Windows 11 guest type. Choosing **Windows Server 2022** corrected the mismatch. |
| The VM returned to EFI network boot | With the ISO connected, select the virtual CD/DVD in the firmware boot menu and catch the boot prompt. |
| Restart stayed on **Getting Windows ready** | I left the guest running instead of forcing a reset. It returned to Server Manager, where I verified the new hostname. |

## 2. Patch Windows and rename the guest

1. Use temporary NAT while running Windows Update. Install available updates and restart the guest as required.
2. In **Server Manager → Local Server**, open **Computer name**, choose **Change**, and enter **DC1**. Renaming the VMware tab does not rename the Windows guest.
3. Restart and sign back in. Confirm **DC1** in **Local Server** or with **hostname**.

## 3. Isolate the network and verify IPv4

1. In Workstation, open **VM → Settings → Network Adapter**. Select **Host-only** and keep the virtual adapter connected. Do not bridge the lab onto a home or production LAN.
2. In **Edit → Virtual Network Editor**, select **VMnet1**. Note its actual subnet, mask, and DHCP range. Host-only guests can communicate with the host and other guests on that virtual network; it is not a separate physical network.
3. On DC1, open **ncpa.cpl → Ethernet → Properties → Internet Protocol Version 4 (TCP/IPv4)**. Pick an unused static address on the VMnet1 subnet outside the DHCP range. Leave the default gateway and alternate DNS blank for this isolated setup. Set preferred DNS to DC1’s own static address for the upcoming AD-integrated DNS role. That setting alone does not mean DNS is installed or working.
4. Run **ipconfig /all** inside DC1. Check that the expected adapter has the static address, subnet mask and preferred DNS, with no default gateway. Confirm that any future client is on the same virtual network and points to DC1 for lab DNS before joining the domain.

The table below uses **example addresses**. Use the subnet and DHCP range VMware actually shows on your host.

| Setting | Example |
| --- | --- |
| VMnet1 subnet | 192.168.50.0/24 |
| DHCP pool | 192.168.50.128–192.168.50.254 |
| DC1 static IPv4 and preferred DNS | 192.168.50.10 |
| Subnet mask | 255.255.255.0 |
| Default gateway and alternate DNS | Blank |

## 4. Take the pre-AD snapshot

In Workstation, open **VM → Snapshot → Take Snapshot** and name it **DC1 - Before Active Directory**. This captures the standalone lab VM after patching, renaming, and setting IPv4. It is a convenient stopping point before promotion, not an Active Directory backup or a production recovery plan.

## What I verified

- [x] Windows Server 2022 Standard Evaluation with Desktop Experience booted into Server Manager.
- [x] Windows was updated and rebooted.
- [x] The guest returned after the rename reboot and showed DC1.
- [x] Host-only networking and the static IPv4 settings were checked.
- [x] A pre-AD snapshot was taken.

## Next exercises, not yet completed

1. **Active Directory and DNS.** Check whether the AD DS role is installed. Promote DC1 into a new lab-only forest such as **adlab.test**. After reboot, verify AD DS and DNS, including the domain’s DNS service records, before joining a client. Keep the Directory Services Restore Mode password private.
2. **User support and Group Policy.** Join a Windows 11 Pro or Enterprise client to the domain. Create synthetic users, groups, and organizational units. Practice onboarding and a password reset, then use Group Policy to map a test share. Verify access with a permitted user and a user who should be denied; use **gpresult /r** to compare the applied policies.
3. **File-server migration.** Create a small synthetic SMB share on a member server. Baseline files, share permissions, NTFS permissions, and client access. Move the share to a replacement server and repeat the same checks as a standard user. Document the cutover and when to restore the previous share path if checks fail.
4. **Domain controller migration.** Add a Windows Server 2025 domain controller in the test domain. Verify DNS, replication and client sign-in. Transfer and verify the FSMO roles before considering retirement of DC1. Run only the guests needed for this exercise to stay within host memory.

This repository documents a lab with synthetic data. It does not include real account details, credentials, actual network addresses, disk images, or production configuration.

## References

- [Broadcom: VMware Workstation Pro downloads and licensing](https://knowledge.broadcom.com/external/article/368667/download-and-license-free-vmware-desktop.html)
- [Microsoft: Windows Server 2022 Evaluation](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022)
- [Microsoft Learn: Install Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-)
- [Microsoft Learn: Upgrade domain controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/upgrade-domain-controllers)
