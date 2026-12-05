# Setup Guide — Active Directory Lab on Proxmox

A step-by-step, reproducible walkthrough for building the Windows Server 2022 domain
controller and joining a client, on a Proxmox host.

---

## Prerequisites

- A running **Proxmox VE** host with internet access and enough resources
  (~2 GB for the host + 5 GB for the DC + 4 GB per client).
- ISOs uploaded to Proxmox:
  - **Windows Server 2022** evaluation (Microsoft Evaluation Center — 180-day, free)
  - **Windows 11** (Microsoft "Download Windows 11 Disk Image (ISO)")
- A static IP address picked out for the DC (and one for each client) that sits outside
  your router's DHCP range.

---

## Part 1 — Create the Domain Controller VM

In the Proxmox UI, I created a VM and set it to these values:

| Tab | Setting | Value |
|---|---|---|
| General | Name | `DC01` |
| OS | ISO | Windows Server 2022 |
| OS | Type / Version | Microsoft Windows / 11-2022 |
| System | Machine / BIOS | `i440fx` / `SeaBIOS` |
| System | QEMU Agent | enabled |
| Disks | Size / Bus | `60 GB` / SATA |
| CPU | Cores / Type | `2` / `host` |
| Memory | RAM | `5120 MB` |
| Network | Bridge / Model | `vmbr0` / Intel E1000 |

<img width="715" height="538" alt="Creating Virtual Machine" src="https://github.com/user-attachments/assets/e3403aa1-6cee-4ee8-869e-0e3cb0f0f308" />


---

## Part 2 — Install Windows Server 2022

1. Boot from the ISO.
2. Set language/keyboard.
3. Edition: **Windows Server 2022 Standard (Desktop Experience)**.

<img width="1025" height="822" alt="Windows Version Selection" src="https://github.com/user-attachments/assets/05c5e828-a6d8-45ef-b27d-64819613ea43" />


4. At first boot, I set the **Administrator** password.
5. Logging in: in the Proxmox console, I used the **Ctrl+Alt+Del** toolbar button, then my password.
6. I was greeted by Windows Server Manager automatically opening.

<img width="1016" height="825" alt="Windows Server Manager Open" src="https://github.com/user-attachments/assets/f92f7209-1912-4954-912e-52c3d3e69553" />



---

## Part 3 — Base configuration

**Rename the computer**:
I renamed the computer to "DC01"

1. Server Manager → Local Server → click the computer name.
2. Change → set name to `DC01` → OK → restart.

**Set a static IP with self-referencing DNS.** Open network adapter settings
(`Win + R` → `ncpa.cpl` → adapter → **Properties** → **Internet Protocol Version 4** →
**Properties**) and set:

- **IP address / Subnet mask / Default gateway** — the static address you picked for the DC.
- **Preferred DNS server** — the DC's own IP. It will be the domain's DNS server.

Verify with:
```
ipconfig /all
```
Confirm the IPv4 address is correct, `DHCP Enabled: No`, and `DNS Servers` shows the DC's
own IP.

---

## Part 4 — Install AD DS and promote to Domain Controller

**Install the role:**
1. Server Manager → **Manage** → **Add Roles and Features**.
2. Installation type: *Role-based or feature-based* → your server → **Server Roles**.
3. Check **Active Directory Domain Services** → **Add Features** when prompted.
4. Next through the screens → **Install**.

<img width="773" height="554" alt="Installing" src="https://github.com/user-attachments/assets/42423f36-d9c4-43e2-9187-3981d011410f" />


**Promote the server:**
1. Click the yellow flag → **Promote this server to a domain controller**.
2. **Add a new forest** → Root domain name: `lab.local`.

<img width="689" height="332" alt="Promoting to DC" src="https://github.com/user-attachments/assets/5a83f20c-6571-4404-80e5-8ee20ff94a08" />


3. Domain Controller Options:
   - Leave functional levels at default (Windows Server 2016 is the max on 2022).
   - Keep **DNS server** checked.
   - Set the **DSRM** (Directory Services Restore Mode) recovery password.
4. **DNS Options:** ignore the delegation warning (expected for a standalone forest).
5. **NetBIOS name:** confirm the auto-filled value (e.g. `LAB`).
6. Paths → defaults → **Review** → **Prerequisites Check** → **Install**.

The server reboots. Logins now read `LAB\Administrator` — the domain is live.

Verify the DC's health with:
```
dcdiag
```

---

## Part 5 — Create directory objects

In **Active Directory Users and Computers (ADUC)** (Tools → ADUC):

1. **OU:** right-click `lab.local` → **New → Organizational Unit** → `Lab Users`.

<img width="307" height="390" alt="Organizational Unit Created" src="https://github.com/user-attachments/assets/917b5843-e3d3-45d4-9c1d-c70d315dbddb" />


2. **User:** right-click `Lab Users` → **New → User** →
   - Name: `Test User`, logon: `testuser`
   - Set a compliant password (must not contain the username)
   - Uncheck *"must change password at next logon"*; check *"password never expires"*

<img width="428" height="370" alt="New User Creation" src="https://github.com/user-attachments/assets/54abcce2-06f8-4c08-b6fe-60c72faf80c5" />

    
3. **Group:** right-click `Lab Users` → **New → Group** → `Lab Team` (Global / Security).
4. **Membership:** double-click `Lab Team` → **Members** → **Add** → `testuser` →
   **Check Names** → OK.

<img width="750" height="517" alt="Adding New User to Group" src="https://github.com/user-attachments/assets/17b11fc2-3458-4166-89ef-eadd4da2550b" />


---

## Part 6 — Build the first client

Create `WIN11-A` in Proxmox. Windows 11 requires UEFI + Secure Boot + TPM, so this VM
differs from the DC:

| Tab | Setting | Value |
|---|---|---|
| General | Name | `WIN11-A` |
| OS | ISO / Version | Windows 11 / 11-2022 |
| System | Machine | `q35` |
| System | BIOS | `OVMF (UEFI)` + add EFI disk |
| System | TPM | Add TPM State, v2.0 |
| Disks | Size / Bus | `64 GB` / SATA |
| CPU | Cores / Type | `2` / `host` |
| Memory | RAM | `4096 MB` |
| Network | Bridge / Model | `vmbr0` / Intel E1000 |

**Install:** boot the ISO → *"I don't have a product key"* → **Windows 11 Pro**
→ Custom install → 64 GB disk.

**Local account bypass** (Win11 pushes a Microsoft account; a domain client wants a local one):
1. At the network/sign-in screen press **Shift + F10** for a command prompt.
2. Run:
   ```
   OOBE\BYPASSNRO
   ```
3. The VM reboots; choose "I don't have internet" → "Continue with limited setup".
4. Create a local account with a password you record.

---

## Part 7 — Point the client at the DC for DNS

The client has to use the DC as its DNS server, or it can't find `lab.local` and the
domain join fails.

1. `Win + R` → `ncpa.cpl` → Ethernet adapter → **Properties**.
2. **Internet Protocol Version 4 (TCP/IPv4)** → **Properties**:
   - **IP address / Subnet mask / Default gateway** — the client's static address.
   - **Preferred DNS server** — the DC's IP.
3. Uncheck **Internet Protocol Version 6 (TCP/IPv6)**. This is a lab shortcut: with IPv6
   on, the client can get DNS from the router over IPv6 and skip the DC. Microsoft doesn't
   recommend disabling IPv6, so on a production network you'd leave it on and point the
   client's IPv6 DNS at the DC instead.

<img width="782" height="588" alt="Disabling IPV6" src="https://github.com/user-attachments/assets/6e176d0e-d415-4ad3-9954-d19d6be73b34" />


**Verify name resolution** before trying to join:
```
nslookup lab.local
ping lab.local
```
`nslookup` should answer from the DC's IP, and `ping` should get replies.

<img width="1106" height="614" alt="Pinging User Computer" src="https://github.com/user-attachments/assets/c48a9a9f-e671-46bf-8f05-1badc6e638b9" />


---

## Part 8 — Join WIN11-A to the domain

1. `Win + R` → `sysdm.cpl` → **Computer Name** tab → **Change**.
2. Computer name: `WIN11-A`.
3. **Member of** → **Domain:** `lab.local` → OK.

<img width="328" height="416" alt="Joining lab.local Domain" src="https://github.com/user-attachments/assets/c1d0a58c-b5cc-4b10-b541-858c5a008765" />


4. When prompted, enter domain admin credentials (`LAB\Administrator`).
5. Windows confirms the join:

<img width="260" height="146" alt="Joined lab.local Domain Welcome Message" src="https://github.com/user-attachments/assets/67da140b-a95c-4314-900e-293a50b42c10" />


6. Restart the client. `WIN11-A` now shows up under **Computers** in ADUC on the DC.

---

## Part 9 — Log in as a domain user and verify

1. At the sign-in screen choose **Other user** and log in as `LAB\testuser`
   (the user created in Part 5).
2. Windows builds a new profile for the domain user and loads the desktop.

<img width="1282" height="806" alt="Windows 11 User Boot Up" src="https://github.com/user-attachments/assets/66203b1d-5454-4654-a667-e0ee51cc95c2" />


3. Open Command Prompt and confirm who's logged in:
   ```
   whoami
   ```
   It returns `lab\testuser`. The client is authenticating against the domain controller.

<img width="1114" height="612" alt="WhoAmI" src="https://github.com/user-attachments/assets/ae4d139a-836d-4dc0-8ca0-8b5663cb8dba" />


---

## Troubleshooting notes

| Problem | Fix |
|---|---|
| Windows can't see the disk at install | Disk bus is VirtIO without driver — use SATA, or load virtio-win. |
| Password rejected creating a user | Complexity rule; also can't contain the username. |
| Proxmox memory graph looks maxed | Windows caches free RAM — check the guest's Task Manager for real usage. |
| Client won't join the domain | Client DNS not pointing at the DC — fix Preferred DNS to the DC's IP. |
| Client gets DNS from the router over IPv6 instead of the DC | Point the client's IPv6 DNS at the DC, or as a lab shortcut, uncheck IPv6 on the client adapter (Part 7). |
| Static-IP warning during promotion | Usually IPv6 still on auto; safe if IPv4 is static. |
