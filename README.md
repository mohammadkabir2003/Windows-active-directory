# 🎯 Windows Active Directory Basics Project (with MK)

This project showcases my hands-on learning journey with **Windows Active Directory (AD)**. I created and uploaded a two-part YouTube video series documenting my experience setting up and managing an AD environment from scratch.

📺 Watch the series:
- [Part 1: Windows AD Basics](https://youtu.be/dL3WHwaT-Fs)
- [Part 2: Windows AD Advanced Concepts](https://youtu.be/erSXBDJ7Lf8)

---

## 🛠️ What I Did

- Installed and configured **Active Directory Domain Services (AD DS)** on Windows Server
- Created and managed:
  - **Users**
  - **Computers**
  - **Security Groups**
  - **Organizational Units (OUs)**
- Applied **Group Policy Objects (GPOs)** to enforce rules and policies
- Explored **trust relationships**, **domain/forest structures**, and **permissions**
- Practiced best practices for **securing AD** and managing access control

---

## 💡 Hands-On Skills Learned

### 🔧 Windows Server Setup
- Installed and configured Windows Server as a Domain Controller
- Promoted the server to a DC using `dcpromo` and Server Manager
- Configured AD DS, DNS, and networking during setup

### 🧱 Active Directory Configuration
- Created and organized **user accounts**, **computer objects**, and **Organizational Units (OUs)**
- Designed a logical OU hierarchy based on departments and permissions
- Delegated admin privileges using **Access Control Lists (ACLs)**

### 🛡️ Group Policy (GPO) Management
- Created and linked **Group Policy Objects (GPOs)** to specific OUs
- Configured policies such as password rules, login banners, desktop restrictions
- Forced GPO updates with `gpupdate /force` and verified results using `gpresult` and **Resultant Set of Policy (RSOP)**

### 🔐 Security & Access Control
- Created and managed **security groups** (global, universal, domain-local)
- Applied NTFS and share-level permissions to secure shared folders
- Used group membership for scalable permission assignments

### 🛠️ Directory Management Tools
- Used **Active Directory Users and Computers (ADUC)** for object administration
- Managed GPOs using **Group Policy Management Console (GPMC)**
- Explored **Active Directory Administrative Center (ADAC)** for modern AD features

### 🌲 Domain Trusts and Forests
- Understood the structure and role of **domains**, **trees**, and **forests**
- Learned about **one-way** and **two-way** trust relationships between domains
- Observed trust configuration options in multi-domain environments

### 👤 User Environment Configuration
- Mapped network drives and printers using **logon scripts** and GPO
- Enforced desktop settings and restricted user access to system tools
- Customized the user experience based on role or department



---

## 🧩 Challenges I Faced

| Problem | How I Solved It |
|--------|-----------------|
| Misconfigured domain trust | Researched Microsoft docs and reconfigured DNS settings |
| Group Policy not applying | Used `gpupdate /force` and checked policy inheritance |
| Users unable to log in | Checked user group membership and AD account status |
| GPO conflicts | Used Resultant Set of Policy (RSoP) and GPMC troubleshooting tools |

---

## 📈 Why This Project Matters

This hands-on project helped me:
- Build real-world experience in a key system administration skill
- Strengthen my understanding of enterprise IT infrastructure
- Prepare for certifications (like CompTIA, Microsoft, or cybersecurity tracks)
- Document my learning in a professional, reusable format

---

## 📂 Tech Stack

- 🖥️ Windows Server 2019 / 2022
- 🧠 Active Directory Domain Services
- ⚙️ Group Policy Management Console
- 📽️ OBS Studio (for screen recording)
- 🎓 TryHackMe (for guided labs and practice)

---

## 📬 Contact / Connect

If you'd like to collaborate, ask questions, or view other related projects, feel free to connect:

- 💼 [LinkedIn](https://linkedin.com/in/YOURPROFILE)
- 💻 [GitHub](https://github.com/YOURUSERNAME)
- 📹 [YouTube Channel](https://youtube.com/@YOURCHANNEL)

