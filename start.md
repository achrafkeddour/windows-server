## 🗂 Principles of the Plan

* **Watch + Practice**: After each topic/video, practice it on your own lab.
* **Group by topic**: The playlist mixes topics (AD, DNS, DHCP, Hyper-V). We’ll group them.
* **Go step by step**: Each week focuses on a small set of related skills.

---

## 📝 1. Set Up Your Lab (Week 1)

Before starting the playlist, prepare your lab:

* Install **VMware Workstation** or **Hyper-V** (videos 3–4).
* Download **Windows Server 2019/2022 Evaluation** and **Windows 10/11** evaluation.
* Create:

  * 1 Windows Server VM (domain controller)
  * 1 Windows 10/11 VM (client)

Videos to watch/practice:

* #1, #2 (Introduction)
* #3 (Virtualization)
* #4 (Install VMware Workstation)
* #5 (Install Windows 10)
* #6 (Install Windows Server)

---

## 📝 2. Active Directory & Domain Basics (Week 2–3)

Focus on AD DS and joining clients to a domain.

Videos:

* #7 Setup Active Directory
* #8 Active Directory Objects
* #9 Join to Domain
* #10 AD DS lecture
* #11–15 AD & Join Domain labs
* Practice: Create users, groups, and OUs; join your client to the domain.

---

## 📝 3. Group Policy (Week 4)

Learn GPO creation and management.

Videos:

* #16 Group Policy intro
* #17–20 Group Policy sessions
* #21 Exam LAB AD + GPO
  Practice: Apply a policy to your client VM (like disabling Control Panel).

---

## 📝 4. Storage & Permissions (Week 5)

Handle storage, sharing, NTFS permissions, quotas.

Videos:

* #22–#32 (Storage, sharing, NTFS, quotas, FSRM, home folders)
  Practice: Create shared folders, set NTFS vs share permissions, test with users.

---

## 📝 5. DHCP & DNS (Week 6)

Configure networking services.

Videos:

* #34–#38 DHCP & DNS
  Practice: Make your server hand out IP addresses to your client. Set DNS zones.

---

## 📝 6. Printing, Updates, Deployment (Week 7)

Services beyond AD/DNS/DHCP.

Videos:

* #40–#41 Print Server
* #42–#43 WSUS
* #44–#48 WDS (Deployment)
  Practice: Add a print server role, configure WSUS, experiment with WDS if possible.

---

## 📝 7. Backup, Core, Hyper-V (Week 8)

More admin essentials.

Videos:

* #49–#50 Windows Server Backup
* #51–#52 Server Core
* #53–#55 Hyper-V
  Practice: Back up your server; practice Hyper-V replication.

---

## 📝 8. Remote Management & Web Server (Week 9)

Remote tools and IIS.

Videos:

* #56–#60 (RSAT, RDP, Remote Assistance, IIS)
  Practice: Connect remotely to your server; deploy a small IIS website.

---

## 📝 9. Advanced AD (FSMO, ADC, Partitions) (Week 10)

Deep AD features.

Videos:

* #62–#68 (ADC, FSMO roles, AD Partitions)
  Practice: Transfer FSMO roles, create an additional DC.

---

## 📝 10. CMD, Security, Final Projects (Week 11–12)

Wrap up with command line, revision labs, and projects.

Videos:

* #69 CMD basics
* #74–#77 Labs + Projects
  Practice: Do the labs exactly as shown, then try creating your own scenario.

---

## 📅 Suggested Timeline

| Week  | Topic                 | Playlist Sections |
| ----- | --------------------- | ----------------- |
| 1     | Setup lab             | #1–6              |
| 2–3   | Active Directory      | #7–15             |
| 4     | Group Policy          | #16–21            |
| 5     | Storage & Permissions | #22–32            |
| 6     | DHCP & DNS            | #34–38            |
| 7     | Printing, WSUS, WDS   | #40–48            |
| 8     | Backup, Core, Hyper-V | #49–55            |
| 9     | Remote & IIS          | #56–60            |
| 10    | Advanced AD           | #62–68            |
| 11–12 | CMD + Labs + Project  | #69–77            |

---

## 🛠 Extra Tips

* **Hands-on**: After each video, immediately do it yourself on the lab.
* **Take notes**: Write commands and steps you used; it’ll help later.
* **Repeat labs**: The more times you build AD/DNS/DHCP from scratch, the more confident you’ll be.
* **Build a final project**: Combine AD, GPO, DHCP, DNS, file server, IIS into one working lab.


