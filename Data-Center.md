# Data Center Specifications

The laboratory data center hosts the virtualized infrastructure need for the version control, wiki, issue tracker and the continuous integration system. It acts as a centralized infrastructure manager for the development workstations with orchestration, backup and test environment provider as it's side role.

### Hardware
* Wifi router IEEE 802.11ac
* 20 ports GB switch
* compute node with a minimum of 12 logical processors and 16 GB RAM
* storage node with a minimum of 5 TB available storage on RAID 5 or 6

### Virtual Host
* Windows Server 2012 R2 Data Center Edition
* Hyper-V 2012 R2

**Virtual machines**

1. Code management (Ubuntu 14.4)
2. Continuous integration (Win 2012 R2)
3. Infrastructure management (Win 2012 R2)

### Code Management VM

### [GitLab Community Edition](https://about.gitlab.com/features/#community)

**Features**
* identity provider for students and trainees 
* dev collaboration
* code versioning
* code reviews
* Wiki style documentation
* issue tracker 

**VM Setup**
* 6 VCPU
* 4 GB RAM
* Ubuntu Server 14.4

**Prerequisites**
* Ruby
* Python
* Nginx
* Nodejs
* Redis
* PostgreSQL

### Continuous Integration VM

### [Jenkins CI](https://jenkins-ci.org/)

**Features**
* build management
* release management
* deployment automation
* test orchestration

**VM Setup**
* 6 VCPU
* 6 GB RAM
* Windows Server 2012 R2

**Prerequisites**
* JRE 1.8
* JDK 1.8
* Jetty
* Git SCM
* Android SDK

**Jenkins plugins for Android**
* Android Emulator Plugin 
* Git Client Plugin
* Git Plugin
* Gradle Plugin
* JavaDoc Plugin 
* JaCoCo Plugin (code coverage for unit testing)
* JUnit Plugin (unit testing reporting)

### Infrastructure management VM

VeriTech infrastructure management system

**Features**
* infrastructure desire state configuration
* infrastructure health monitoring
* virtual machine orchestration for Hyper-V
* automated maintenance tasks for workstations and servers
* centralized event logging
* backup management

**VM Setup**
* 4 VCPU
* 4 GB RAM
* Windows Server 2012 R2

**Prerequisites**
* IIS
* ASP.NET
* Redis
* PostgreSQL
* AOMEI PXE Boot
* Windows PowerShell DSC Server
* Windows Server Update Services WSUS