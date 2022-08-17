# LAPS Setup and Configuration

A few years ago I was apart of a project to manage local administrator accounts using an enterprise PAM tool. Since completing that project I heard of LAPS and wondered what it brings to the table. At a high level LAPS, Local Administrator Password Solution, provides a way to manage local admin passwords on domain joined machines. The reason this is important is because LAPS helps to solve the problem of password reuse. At least for local accounts in domain joined machines. The goal of this write up is to get LAPS configured and to play around with its functionality.

## Sections
### Lab Environment
My lab environment consists of three windows machines running on VMware Workstation Player. The machines consists of two servers (one will server as the DC and the other a domain joined server) running Windows Server 2019. The third machine is a windows 10 host playing the part of an end user.

Standing up the domain controller from a fresh Windows Server 2019 install.
1. Login to the Server 2019 machine. 
2. Rename machine. I renamed my machine to 'lab-ad'.
2. Set static IP

![staticIP and rename computer](https://user-images.githubusercontent.com/101422939/185184375-9cb1d444-fbdd-44b7-bf7d-5c187ced461b.png)


3. Install Active Directory Domain Services (ADDS) by going to Server Manager -> Manage -> Add Roles and Features
4. Choose Next through Installation Type and Server Selection
5. At Server Roles select Active Directory Domain Services

![ADDS](https://user-images.githubusercontent.com/101422939/185184794-bca88f69-a694-4867-a9ad-88e20b48b8b3.png)

6. Click next though Features and AD DS. On the confirmation page choose install.

![ADDS install successful](https://user-images.githubusercontent.com/101422939/185184976-fd7d92e4-dce2-43bc-9316-f72618eff074.png)


7. Once the Active Directory Services install is successful head back to Server Manager. Click the flag icon and choose 'Promote this server to a domain controller'.

![promote to DC](https://user-images.githubusercontent.com/101422939/185185015-9f43beb1-a5e3-4f08-8451-63d51c78f45d.png)

8. You are now prompted with a Active Directory Domain Services Configuration Wizard.
* Deployment Configuration: Choose Add a new forest and enter your Root domain name. Here I called mine playground.lab. 
* Domain Controller Options: Leave Forest and Domain functional level at 'Windows Server 2016'. Set a password for DSRM. This should be secure but since this is my lab environment I chose something fairly simple. 
* Additional Options: Leave defaults and click next
* Paths: Leave defaults and click next
* Review Options: Review the options and click next
* Prerequisite Check: You should receive a message that reads, "All prerequisite checks passed successfully." Click install. Once the install is complete you machine will reboot.

![prereq passed](https://user-images.githubusercontent.com/101422939/185190845-7d269a46-71b5-49e5-9a2f-060073f652dc.png)

Once the reboot is complete you should see the login screen. The login screen shot display the username as playground\Administrator. This means we are joined to the domain. Another way to check that we are joined to the domain is to open Server Manager as seen below.

![domain joined](https://user-images.githubusercontent.com/101422939/185192857-2b7055d2-e199-407c-8bd8-ca36da6dca3e.png)

The next step is to going the server and Windows 10 machine to the domain. This is pretty straightforward so I will not provide steps here. 

### LAPS install and configuration
### Managing local admin with LAPS