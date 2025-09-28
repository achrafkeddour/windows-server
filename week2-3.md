## 🗂 Week 2: Active Directory Domain Services (AD DS) and Domain Joining

---

### 1️⃣ **Active Directory Overview (AD DS Lecture)**

Active Directory Domain Services (AD DS) is Microsoft’s directory service. It stores information about objects on a network and makes it easy for admins to manage them centrally.

* **Directory**: Database of objects (users, groups, computers, printers).
* **Domain**: Security and administrative boundary.
* **Domain Controller (DC)**: Server running AD DS; authenticates users, enforces policies.
* **Key Benefits**:

  * Centralized authentication (users sign in once to access resources)
  * Group policy for security settings
  * Scalable & hierarchical structure

**Core Components**:

* **Objects**: Users, Groups, Computers, Organizational Units (OUs).
* **Schema**: Rules defining object classes and attributes.
* **Replication**: Keeps data consistent across domain controllers.

---

### 2️⃣ **#7: Setup Active Directory (Install AD DS Role)**

**Goal:** Promote your Windows Server to a Domain Controller.

**Steps**:

1. **Server Manager → Manage → Add Roles and Features**

   * Select **Role-based or feature-based installation**.
   * Choose your server.
   * Check **Active Directory Domain Services (AD DS)**.
   * Click **Add Features** when prompted.
   * Finish wizard → **Install**.

2. **Promote to Domain Controller**

   * After installation, click the yellow triangle in Server Manager → **Promote this server to a domain controller**.
   * Choose:

     * **Add a new forest** (first DC).
     * Enter root domain name (example: `lab.local`).
   * Set **Directory Services Restore Mode (DSRM) password**.
   * Accept defaults (DNS, Global Catalog).
   * Reboot server.

3. **Verify Installation**

   * Server now acts as **Domain Controller**.
   * DNS zones created automatically.

---

### 3️⃣ **#8: Active Directory Objects**

| Object Type                  | Description                                                                |
| ---------------------------- | -------------------------------------------------------------------------- |
| **User**                     | Represents a person or service account.                                    |
| **Group**                    | Collection of users/computers for permissions. (Security vs. Distribution) |
| **Computer**                 | Represents a workstation or server joined to the domain.                   |
| **OU (Organizational Unit)** | Logical container for grouping objects and applying Group Policy.          |

**Best Practices**:

* Create OUs to mirror your organization (e.g. `Sales`, `IT`, `HR`).
* Place users, groups, and computers into relevant OUs.
* Avoid changing default “Users” and “Computers” containers; use custom OUs instead.

**Lab — Create Objects**:

* Open **Active Directory Users and Computers (ADUC)** (Start → Tools).
* Right-click domain name → **New → Organizational Unit**.
* Create a new **User** (with a password).
* Create a **Group** and add the new user.
* Explore properties (profile path, logon script).

---

### 4️⃣ **#9: Join Client to Domain**

**On Windows 10 Client VM**:

1. Ensure the **client’s DNS points to the Domain Controller’s IP**.

   * `Control Panel → Network and Internet → Network and Sharing Center → Adapter settings → IPv4 properties`.
   * Enter DC’s IP for DNS server.

2. **Join the Domain**:

   * Right-click **This PC → Properties → Advanced system settings** → **Computer Name → Change**.
   * Select **Domain** and enter your domain (e.g. `lab.local`).
   * Enter domain admin credentials when prompted.
   * Restart client.

3. **Verify Domain Join**:

   * Log in using a domain account.
   * On the DC, check **ADUC** → Computers container; the client should appear.

---

### 5️⃣ **#10: AD DS Lecture Key Points Recap**

* Authentication & Authorization managed by DC.
* DNS is tightly integrated with AD.
* Group Policy for mass configuration.
* FSMO roles (Flexible Single Master Operations) handle special tasks:

  * Schema Master
  * Domain Naming Master
  * RID Master
  * PDC Emulator
  * Infrastructure Master

---

### 6️⃣ **#11–#15: AD & Join Domain Labs**

**Lab 1: Create OUs and Users**

* Create OUs: `Staff`, `IT`, `HR`.
* Create test users in each OU.

**Lab 2: Create Groups**

* Create Security Groups for each OU.
* Add users to groups.

**Lab 3: Join Multiple Clients**

* Add 2–3 Windows 10 clients to the domain.
* Place computer objects into their OUs.

**Lab 4: Test Permissions**

* Create a shared folder on the DC.
* Grant access to a specific group.
* Test from client logins.

**Lab 5: Group Policy Introduction**

* Create a GPO at the OU level (e.g., set a desktop background or restrict Control Panel).
* Link it to the OU and verify it applies to client machines.

---

### 7️⃣ **Troubleshooting Tips**

* **DNS issues** cause 90% of domain join problems. Always check DNS settings first.
* Ensure **time synchronization** between server and clients.
* Use **`ping domain.local`** to verify name resolution.
* Check **Event Viewer** for authentication errors.

---

### ✅ **Summary Table**

| Task                    | Tool                                   |
| ----------------------- | -------------------------------------- |
| Install AD DS           | Server Manager                         |
| Create Domain           | AD DS Configuration Wizard             |
| Create Users/Groups/OUs | Active Directory Users & Computers     |
| Join Clients            | System Properties on Client PC         |
| Manage Policies         | Group Policy Management Console (GPMC) |

---

### 🎯 **Your Action Plan This Week**

* **Install AD DS** on your server & promote to DC.
* **Create domain objects** (OUs, users, groups).
* **Join at least one client machine** to the domain.
* **Experiment** with logins, permissions, and basic Group Policies.

---
