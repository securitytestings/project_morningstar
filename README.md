# The Morningstar Primary School IT Infrastructure
## Project Overview
**Project 2 – School Management** is an infrastructure project for _The Morningstar_, a primary school opening in a newly completed housing estate.
The project creates one managed working environment so staff no longer rely on separate agendas, spreadsheets, or personal systems. The implementation prioritizes:
- Protection of sensitive student and staff data
- Centralized identities, profiles, files, and applications
- Reliable access to shared and role-specific resources
- Availability of a network printer and the principal's separate printer
- Open-source software for the website and database
- Timely procurement and delivery of network components
## Scope
The environment supports 11 users:
| Role | Users | Primary access |
|---|---:|---|
| Teachers | 7 | General share, private/teacher area, school website data, attendance and progress records |
| Administrative staff | 2 | General share and website administration |
| Principal | 1 | General share and website administration; dedicated private printer |
| Part-time administrator and web designer | 1 | Administrative access to the environment, excluding private drive contents |
### User Requirements
**Teachers**
- Enter and update attendance
- Track courses and student progress
- Maintain appointments and personal notes
- View and manage their own students
- Access both the general network share and their private environment
**Administration**
- Access the general network drive
- Publish announcements and events through the school website
**Principal**
- Access the general network drive
- Publish announcements and events through the school website
- Use a printer dedicated to the principal
**Administrator and web designer**
- Perform part-time administration and website design tasks
- View administrative resources required for support
- Access the general environment but not the contents of private teacher drives
## Proposed Infrastructure
```text
                         Internet
                            |
                       IPFire Firewall
                            |
                      Internal Network
                            |
          +-----------------+-----------------+
          |                 |                 |
   Windows Server AD      File Server      Web & Database
   (Windows Server 2025)  (SMB/NFS)        (Linux/open source)
          |                 |
     Domain services    Private & General
     DNS, DHCP, GPO     network shares
          |
  +-------+-------+
  |               |
Windows 11 PCs  Linux Client
  |               |
Network printer + principal printer
```
### Core Components
| Component | Planned platform | Purpose |
|---|---|---|
| Active Directory domain | Windows Server 2025 | Identity, authentication, users, groups, DNS/DHCP integration, GPO |
| File server | Windows Server or SMB-based Linux | General and private network shares |
| Database | Open-source database | Attendance, progress, student, course, and website data |
| Web server | Open-source web server | School website and web-based applications |
| Firewall | IPFire | Network segmentation, routing, filtering, and internet protection |
| Fixed clients | Windows 11 | Standard staff workstations |
| Specialist client | Linux | Linux-based workstation for one teacher |
| Network printing | Shared network printer | Printing for staff devices |
| Principal printing | Dedicated printer | Separate printer for the principal |
> **Version note:** the original brief mentions Windows Server 2022 and Windows Server 2025. The technical detail in the assignment identifies Windows 2025 Active Directory Server, so this README treats Windows Server 2025 as the target unless the project supervisor confirms otherwise.
## Access Control Matrix
| Resource | Teachers | Administration | Principal | Administrator / designer |
|---|---|---|---|---|
| General network share | Read/write | Read/write | Read/write | Read/write for administration |
| Private teacher drives | Assigned private area | No | No | No |
| Attendance and progress | Read/write for own students | Limited/reporting access where assigned | View/report | Support access only if required |
| Website content | No by default | Create and edit | Create and edit | Create and edit |
| Network printer | Yes | Yes | Yes | Yes |
| Principal printer | No | No | Yes | No |
| Active Directory administration | No | No | No | Limited as role requires |
Access should be assigned to AD security groups rather than individual users wherever possible. Private teacher areas must be protected with least-privilege permissions, and the website account must not have access to student data unless explicitly required.
## Active Directory Design
### Suggested Organizational Unit Structure
```text
TheMorningstar
├── Users
│   ├── Teachers
│   ├── Administration
│   ├── Principal
│   └── Administrator-Web-Designer
├── Computers
│   ├── Windows11
│   └── Linux
├── Servers
└── Groups
```
### Suggested Security Groups
- `GRP_TEACHERS`
- `GRP_ADMINISTRATION`
- `GRP_PRINCIPAL`
- `GRP_WEBSITE_ADMIN`
- `GRP_NETWORK_PRINTER`
- `GRP_ADMINISTRATOR_DESIGNER`
- `GRP_GENERAL_SHARE`
- `GRP_TEACHER_PRIVATE`
### Roaming Environment
Staff must log in on any fixed PC and receive their own desktop, applications, and files. Use the following Windows capabilities:
- Active Directory domain authentication
- Roaming profiles or, preferably, folder redirection for documents, desktop, downloads, and other key folders
- Group Policy Objects for security and software configuration
- Domain-joined Windows 11 clients
- Shared printers deployed through Group Policy
- SMB network shares protected by AD security groups
The Linux client should join or integrate with the identity environment where practical. It must receive equivalent access to approved general and private resources without weakening Windows or SMB permissions.
## Open-Source Web and Database Layer
The web and database services should run on Linux virtual machines and use open-source software. A practical implementation is:
- **Web server:** Apache or Nginx
- **Database:** PostgreSQL or MariaDB
- **Application:** A privacy-conscious school management application or a separately developed web application
- **Reverse proxy/TLS:** Nginx or Apache with HTTPS certificates
- **Access:** Database and application accounts separated by role
The database and web server should not use the same account or permissions. Administrative database access must be restricted to the administrator role and protected through MFA or strong authentication where supported.
## Security and Privacy
- Apply role-based access control and least privilege
- Encrypt sensitive data in transit with HTTPS/TLS and SMB best practices
- Restrict private drive access to the assigned teacher
- Prevent the website designer account from opening private teacher shares
- Use individual accounts; do not share credentials
- Enforce strong passwords and account lockout policies
- Keep Windows Server, Windows 11, Linux, IPFire, web server, and database software updated
- Limit external firewall rules to documented services
- Enable centralized logging and review logs regularly
- Back up Active Directory, the file server, database, web configuration, and key virtual machines
- Test restoration of the database and file shares
- Keep backups separated from normal administrative access
- Minimize collected student data and define retention rules
## Backup and Recovery
At minimum, create separate backup plans for:
1. Active Directory configuration and system state
2. General network share
3. Private teacher shares
4. Database
5. Web application and configuration
6. Virtual machine snapshots, used as an additional recovery mechanism rather than as the sole backup
Backups should be scheduled regularly and protected against accidental or unauthorized deletion. Recovery testing should confirm that a user account, file share, database, or virtual machine can be restored within an agreed recovery target.
## Printer Configuration
### Network Printer
- Publish the printer through Active Directory
- Add `GRP_NETWORK_PRINTER` to the printer security settings
- Deploy the printer to the standard desktop environment using Group Policy
- Test printing from both Windows 11 and Linux clients
### Principal Printer
- Configure the principal's dedicated printer separately
- Restrict access to the principal account or a dedicated principal printer group
- Do not deploy the principal printer as a general network printer
## Implementation Plan
### Week 1 – First Assignment
- Review the project brief
- Confirm final server, client, and software versions
- Identify team responsibilities
- Inventory required hardware and network components
- Create the Proxmox virtual machine plan
### Week 2 – Requirements
- Confirm role and access requirements
- Define account names and security groups
- Create the network and IP addressing plan
- Document storage, backup, and printer requirements
- Create security and acceptance criteria
### Week 3 – Plan of Action
- Build the Windows domain and clients
- Configure IPFire
- Configure file, web, and database services
- Create user accounts and test Group Policy
- Implement shares and permissions
- Configure printers
- Prepare testing and documentation
### Week 4 – Last Adjustment
- Correct issues found in internal testing
- Complete backup and restore checks
- Check data separation and role permissions
- Finalize configuration records
### Week 8 – Final Project Submission
- Complete final verification
- Verify the environment through the Proxmox project URL
- Submit configuration evidence, documentation, and test results
Team leaders will distribute the project credentials separately. Do not store passwords or private configuration values in this repository.
## Proxmox Environment
Project portal:
**https://proxmox.serverict.nl:53368/**
Credentials are provided only to team leaders and will not be committed to this repository.
## Testing and Acceptance Criteria
The implementation is complete when the following scenarios pass:
- [ ] Seven teacher accounts authenticate successfully
- [ ] Two administration accounts authenticate successfully
- [ ] The principal account authenticates successfully
- [ ] The administrator/web designer account authenticates successfully
- [ ] Each role receives only its assigned permissions
- [ ] Teachers can access the general share
- [ ] Teachers can access only their assigned private area
- [ ] Administrative staff and the principal can manage website content
- [ ] The administrator/web designer cannot access private teacher drives
- [ ] A staff profile is available when that user logs in to another fixed PC
- [ ] Desktop, folder redirection, applications, and files behave consistently by account
- [ ] The shared network printer works from Windows 11 and Linux
- [ ] The principal printer works only for the authorized principal environment
- [ ] The open-source web server displays the website
- [ ] The open-source database accepts application connections and is not publicly exposed
- [ ] IPFire permits required services and blocks unauthorized traffic
- [ ] A file-share backup and restore test succeeds
- [ ] A database backup and restore test succeeds
- [ ] A system and Active Directory restoration test is documented
- [ ] Passwords and secrets are not present in repository files
## Deliverables
The final submission should include:
- Network diagram
- IP addressing and virtual machine inventory
- Active Directory structure and account/group documentation
- File and share permission matrix
- Firewall rule list
- Web and database configuration summary
- Printer configuration
- Roaming profile or folder-redirection configuration
- Backup and restore procedure
- Security and privacy controls
- Test report and screenshots
- Known issues and recommendations
## Repository
This repository contains the project documentation. Infrastructure scripts, configuration exports, diagrams, and test evidence should be placed in clearly named directories as the implementation develops.
