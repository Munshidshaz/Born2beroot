*This project has been create as part of the 42 curriculum by mmohamm2*

##Description
	Born2beRoot is a system administration project focused on setting up and configuring a secure, minimal Linux server.  
	The goal is to understand core Linux administration concepts, security hardening, disk management, and service configuration 
	in a controlled virtualized environment.

	This project emphasizes security, stability, and minimalism following best practices used in real-world server environments.

	This project includes techologies such as;
- > Operating System: Debian 13
- > Virtualization: VirtualBox
- > Disk Management: Logical Volume Manager (LVM)
- > Security:
	- Full disk encryption
	- Password policy enforcement
	- Permission fine-tuning
	- Linux Security Modules (AppArmor)
- > Networking & Services:
  - UFW Firewall
  - Lighttpd Web Server
  - WordPress CMS
  - MariaDB (Database Server)

##Instruction
	The orignal file related to provided hash value is sorted /sgoinfra/student/mmoham	m2 directory.
	
	hash verification 
	locate the *.vdi stored directory (eg: /sgoinfra/student/mmohamm2/*)
	- > sha256sum <image.vdi>

##Resource 
	[www.linode.com](https://www.linode.com/docs/guides/how-to-install-selinux-on-debian-10)
	[www.inmotionhosting.com](https://www.inmotionhosting.com/support/security/open-a-port-in-ufw)
	[www.geeksforgeeks.org](https://www.geeksforgeeks.org/linux-unix/setup-and-configure-an-ftp-server-in-linux)
	[labex.io](https://labex.io/tutorials/linux-how-to-enforce-password-complexity-policies-in-linux-414805i)
	[superuser.com](https://superuser.com/questions/1389435/encrypted-lvm-in-debian-install-is-whole-disk-encrypted)
	[superuser.com](https://superuser.com/questions/1782162/how-can-i-fix-these-apt-repository-errors)
	Chatgpt used resolve debain version and repository mismatch issue. 
	Gemini used create custom text paraser in awk extract the correct data.

##Additional section
	OS selection :
	This implementation is completed using the debain 13. it has been well known 
	for it roboustness for servers. The debain 13 mainly selected to due it's user fri	endlness compared to Rockylinux.
	
	Virtualization platform :
	This implementation utilizes the virtualbox, which free and opensource virtualizat	ion software.

##Project Description

# Mandatory configuration 
System configuration
→ OS : Debain 13 (Stable)
→ Hostname : mmohamm242
→ Primary User : mmohamm2
→ SSH on port 4242
→ Root SSH : Disabled
→ Sudo : Restricted
→ Security Module : AppArmor
→ Firewall : allowed ftp, wwww, ssh (IPv4 Only).

Sodu Configuration
→ Secure path
→ Sudo commands logs stored /var/log/sudo/
→ Sudo input, output logs stored /var/log/sudo/
→ Limited Attempts 3
→ Custom message for wrong password
→ TTY mode enabled for security

Password Policy configuration
→ Expires every 30 days
→ Min number of days 2
→ Mix pass len 10
→ Should be 1 Uppercase.
→ Should be 1 lower case.
→ Should be 1 number
→ Should have 7 characters that are not part of the former password.
→ Password must not include the name of the user
→ Must not contain more than 3 consecutive identical characters

Custom Monitoring Script
→ System architecture, kernel, kernel version, kernel name.
→ Physical CPUS
→ Virtual CPUS
→ RAM usage in percentage
→ Storage usage in percentage
→ CPU Utilization in percentage
→ Last reboot date and time.
→ LVM usage indicator
→ TCP ESTABLISHED connection count
→ Number User
→ IP address and MAC address of the server
→ Count of executed sudo commands
# Bonuse configuration
LVM Configuration
→ /boot Not encrypted
→ home, root, var, srv, swap, tmp, var/log, all the directories configured as LVM.

WordPress Configuration
→ lighttpd web server.
→ Mariadb database.

Additional Services
→ FTP server for admin users.


#	OS selection ( Debain vs Rocky Linux)
	Both Linux distrubuted known for their stability, open-source, community driven. both OS targets different types of users. Debain offers unparalled package variety, flexibility, and community and community, ideal for general use and servers needing vast software, while Rocky Linux provides RHEL compatibility, strong enterprise focus, long-term support and stability. 
	
	#Debain : 
	Pros -> Massive repository, Huge community, highly stable, excellent for desktop and general servers, great for cloud/containers, very flexible.
	
	Cons -> Feels outdated compared to other distribution.
	
	#Rocky Linux : 
	Pros -> Enterprise-grade stability (RHEL clone), Long-term security support, compatible with commercial software, strong for production environements.
 
	Cons -> Low number packages compared to Debain, more focused on enterprise.

#	Linux Security Modules (SELinux vs AppArmor)
	SELinux and AppArmor are Linux security Modules, more specifically Mandatory Access Control (MAC) system used harden the linux system. By the look both looks works similary but the way both works in very different. SELinux is more feature reach has more control on the configuration but less user friendly and hard to congiure. on the other AppArmor has less control but easy to configure and setup. Both restric process actions regardless of user privileges. 
	
	#SELinux:
	Pros -> Suprior Security Granularity, Strong Container Isolation, Role-Based Access Control, Inode-Based Security. 	
	
	Cons -> High Complexity, Steep Learning Curve, Administrative overhead, Hardware/file System requirement.
 
	#AppArmor:
	Pros -> Ease of use, Human-readable profile, Support Learning/Complain mode, easy 	to learn, File system Flexibity. 
	
	Cons -> Lower Granularity, Path Dependency, Lacks Container-to-Container Isolation,No Multi-Level Security.

	
#	Firewall (UFW vs firewalld)
	Firewall provides administor control over the incoming and outgoing network traffic to a specific host. Firewalls can be hardware or software. for this project UFW has been selected as Firewall of choice due to easy of use and project scope doesn't require complix rules.  
	
	#UFW:
	Flat rules-based, Easy to use and configure, always presistence, Ipv4 and Ipv6 supported.	
	
	#Firewalld:
	Supported zone-based trust-level, Complix compared to UFW, Two state (Runtime configuration, permanent configuration,) Ipv4 and Ipv6 support, Flexibility for complex network requirements. 


#	Virtualization (VirtualBox vs UTM):
	The Virtualization software are used to share computing resource between multiple Guest operating, there different type of Virtualization works at different level in system such Host-base Virtualization, Bare-Metal, Hypervisor. For this project Virtualbox has beed used as Virtualization software because it's free, open-source, support all the features required in the project.  	
	
	#Virtualbox:
	The Virtualbox is mature, feature-rich, cross-platform virtualization tool that supports on Linux, MacOS, Windows. it has almost all the feature it's similar paid software has. 

	#UTM:
	It's a GUI desiged for QEMU, which is another similar Virtualization software similar to the Virtualbox. it well optimized run on the MacOS but doesn't have all the feature in the virtualbox.  
