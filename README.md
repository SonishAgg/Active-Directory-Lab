# Active Directory Home Lab — Windows Server 2022 Domain Controller on Proxmox

> **Status:** Complete — the domain controller is live and verified, and a Windows 11
> client is joined to `lab.local` and logging in as a domain user.

A self-hosted Active Directory lab built on a Proxmox homelab. The goal is hands-on
experience with enterprise identity infrastructure — standing up a domain controller,
running DNS, managing users/groups/OUs, and joining client machines to the domain — in a
safe, self-contained environment.

This project is part of a broader homelab and self-hosting learning track.

📘 **Full step-by-step walkthrough with screenshots: [SETUP.md](SETUP.md)**

---

## Why this project

Active Directory is the backbone of the majority of enterprise networks, which
makes it foundational for sysadmin work and one of the most common attack surfaces in
security. Building one end-to-end, rather than reading about it, means understanding how
authentication, DNS, and policy actually fit together.

**Skills demonstrated:**
- Virtualization on Proxmox (VM provisioning, hardware config, networking)
- Windows Server 2022 installation and base configuration
- Active Directory Domain Services (AD DS) deployment
- DNS fundamentals (self-referencing DNS, forest DNS zones, client DNS pointing at the DC)
- Directory administration (OUs, users, groups)
- Joining a Windows 11 client to a domain and authenticating as a domain user
- Static IP addressing and network design decisions
- Troubleshooting (DNS resolution, IPv6 interference)
- Documentation and reproducibility

---

## Tech Stack

**Proxmox host** — hypervisor running the whole lab
- **Network**: single bridge `vmbr0`, static IPs, no DHCP
- **DC01** — Windows Server 2022
  - Role: Domain Controller
  - Runs AD DS and DNS
  - Domain: `lab.local`
  - Static IP, DNS points to itself
- **WIN11-A** — Windows 11 Pro
  - Role: Domain Client
  - Member of `lab.local`
  - Static IP, DNS points to DC01

---

## Environment

### Proxmox host
- Proxmox VE, Intel business workstation (4-core, Haswell-era), enterprise SSD storage.

### DC01 — Domain Controller VM

| Setting | Value |
|---|---|
| OS | Windows Server 2022 Standard (Desktop Experience) |
| Machine / BIOS | i440fx / SeaBIOS |
| Disk | 60 GB, SATA bus (no driver needed at install) |
| CPU | 2 cores, type `host` |
| Memory | 5 GB (4 GB minimum; 5 GB comfortable) |
| Network | `vmbr0`, Intel E1000 model |
| QEMU Agent | Enabled |

### WIN11-A — Client VM

| Setting | Value |
|---|---|
| OS | Windows 11 Pro |
| Machine / BIOS | q35 / OVMF (UEFI) + EFI disk |
| Security | TPM 2.0 device, Secure Boot |
| Disk | 64 GB, SATA bus |
| CPU | 2 cores, type `host` |
| Memory | 4 GB |
| Network | `vmbr0`, Intel E1000 model, IPv6 disabled (lab shortcut) |

---

## Results

- `lab.local` forest deployed on DC01 and verified with `dcdiag`.
- `Lab Users` OU, `testuser` account, and `Lab Team` security group created in ADUC.
- WIN11-A resolves `lab.local` through the DC and joined the domain
  ("Welcome to the lab.local domain").
- Signed in to WIN11-A as `LAB\testuser`; `whoami` returns `lab\testuser`, confirming
  the client authenticates against the domain controller.

The biggest lesson was how much depends on DNS. A client can't find the domain, let alone
join it, unless it's using the DC as its DNS server. I turned off IPv6 on WIN11-A so it
wouldn't pull DNS from my router. That's fine for a lab, but on a real network I'd leave
IPv6 on and point the client's IPv6 DNS at the DC.

---

## Roadmap

- [x] Deploy Windows Server 2022 domain controller (`lab.local`)
- [x] Verify with `dcdiag`
- [x] Create OU, user, and group
- [x] Finish Windows 11 client install (local account)
- [x] Set client static IP with DNS pointed at the DC
- [x] Join `WIN11-A` to the domain and log in as `LAB\testuser`

**Possible extensions:**
- [ ] Clone `WIN11-A` → `WIN11-B` (second client)
- [ ] Group Policy experiments (password policy, drive mapping, desktop lockdown)
- [ ] (Stretch) AD security exploration in the isolated segment
