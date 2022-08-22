# LAPS Setup and Configuration

A few years ago I was apart of a project to manage local administrator accounts using an enterprise PAM tool. Since completing that project I heard of LAPS and wondered what it brings to the table. At a high level LAPS, Local Administrator Password Solution, provides a way to manage local admin passwords on domain joined machines. The reason this is important is because LAPS helps to solve the problem of password reuse. At least for local accounts in domain joined machines. The goal of this write up is to get LAPS configured and to play around with its functionality.

## Lab Environment
My original environment consisted of three windows machines (DC, server, w10 endpoint). However, my host machine was unable to handle the work load so I ended up not using the w10 endpoint. The final environment is a DC (lab-ad) running Windows Server 2019 and a server (lab-filesvr) also running Windows Server 2019.

## Stand up DC from fresh Windows Server 2019 install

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

8. You are now prompted with a Active Directory Domain Services Configuration Wizard. Follow the below steps in the wizard.
* Deployment Configuration: Choose Add a new forest and enter your Root domain name. Here I called mine playground.lab. 
* Domain Controller Options: Leave Forest and Domain functional level at 'Windows Server 2016'. Set a password for DSRM. This should be secure but since this is my lab environment I chose something fairly simple. 
* Additional Options: Leave defaults and click next
* Paths: Leave defaults and click next
* Review Options: Review the options and click next
* Prerequisite Check: You should receive a message that reads, "All prerequisite checks passed successfully." Click install. Once the install is complete you machine will reboot.

![prereq passed](https://user-images.githubusercontent.com/101422939/185190845-7d269a46-71b5-49e5-9a2f-060073f652dc.png)

Once the reboot is complete you should see the login screen. The login screen should display the username as playground\Administrator. This means we are joined to the domain. Another way to check that we are joined to the domain is to open Server Manager as seen below.

![domain joined](https://user-images.githubusercontent.com/101422939/185192857-2b7055d2-e199-407c-8bd8-ca36da6dca3e.png)

The next step is to going the server and Windows 10 machine to the domain. This is pretty straightforward so I will not provide steps here. 

### Installing LAPS
For the installation and setup of LAPS I must give credit to [4sysop](https://4sysops.com/archives/how-to-install-and-configure-microsoft-laps/). I followed their steps however, I did run into a few issues which are detailed below. 

Start by downloading the msi file from [https://www.microsoft.com/en-us/download/details.aspx?id=46899](https://www.microsoft.com/en-us/download/details.aspx?id=46899). Once the file is download, run the msi file. In the Custom Setup page choose Management Tools as seen below. 

![install](https://user-images.githubusercontent.com/101422939/185241560-238e034f-3509-43ec-a7a6-9d043baf5edc.png)

* Note: I attempted to use AdmPwd GPO Extension in the custom setup. However, it did not install the GPO templates for some reason. After some playing around, it seems the Management Tools selections works. 

Install AdmPwd.PS. This module is used to configure LAPS. Open Powershell and run `Install-Module AdmPwd.PS` (This step is not shown in the 4sysops link). You will be prompted asking if you want to install this module. Choose Yes.

Once you have it installed, import the module by running `Import-Module AdmPwd.PS`

Now we must extend the AD schema by running `Update-AdmPwdADSchema`.

The 4sysops link tells us to run `Find-AdmPwdExtendedRights -Identity “Workstations” | ft` as the next step. In my command I replaced `Workstations` with `Computers` since that is where my domain joined machines reside. When running the `Find-AdmPwdExtendedRights` command I got the following error. 

![error](https://user-images.githubusercontent.com/101422939/185222115-34b90e02-2e40-4466-9d1a-c523f2cc3dad.png)

The reason I was getting an error is because `Find-AdmPwdExtendedRights` is expecting an OU and not a container. So, let's create an OU and move our machines into it. 

To create a new OU, open Active Directory Users and Computers. Right click on the domain, go down to New and select Organizational Unit (OU). 

![new OU](https://user-images.githubusercontent.com/101422939/185222789-3b4b7935-fd68-49de-bed0-abd4cf5dd126.png)

I called my OU Domain_Computers. Then I created two sub OU's for Servers and Endpoints. Once my OU's were created I moved my lab-filesvr machine into the Servers OU.

![final-ou](https://user-images.githubusercontent.com/101422939/186028935-af621b89-b18e-48e9-822c-5e65b32a7a89.png)


Now when I run `Find-AdmPwdExtendedRights -Identity 'OU=Servers,OU=Domain_Computers,DC=playgound,DC=lab'` and it completes without error. What this shows us is who has access to the passwords stored in AD. By default only Domain Admins and NT Authority\System have access. 

![extended_rights](https://user-images.githubusercontent.com/101422939/185224187-4061eab3-d57c-417d-9dce-d10dbef98199.png)

The next step is to allow computers to update their own password. To achieve this we run `Set-AdmPwdComputerSelfPermission -Identity 'OU=Servers,OU=Domain_Computers,DC=playgound,DC=lab'`.

We are ready to push the LAPS client component out via GPO.

Open Group Policy Manager, drill down to our Domain_Computers OU and right click to create a new GPO. Give the GPO a name. I called it LAPS.

![new OU](https://user-images.githubusercontent.com/101422939/185232225-142d0b42-67b9-449e-9853-a12a9f747b10.png)

Right click the new GPO you just created and choose Edit. A Group Policy Management Edit pop up will appear. Open `Computer Configuration -> Policies -> Administrative Templates -> LAPS`. This is where we will configure our password polices.

Right click on Password Settings and choose Edit. Once in the password settings select `Enable`. You can see that the default Password Length is 14 and Password Age is 30.

![password Policy](https://user-images.githubusercontent.com/101422939/185242662-083921b3-b64b-4542-b86a-66aa5a1f811a.png)

One other setting we want to enable is `Enable Local Admin Password Management`.

![local admin](https://user-images.githubusercontent.com/101422939/185244757-6b65aa22-3399-4cad-9a52-68663bdc792c.png)

The GPO we just created manages Local Administrator accounts at a high level. Now we need to push the LAPS client to our domain joined machines. 

Inside the same Group Policy Management Editor navigate to `Computer Management -> Policies -> Software Settings` and right click `Software Installer` -> `New` -> `Package`. Choose the LASP msi file we downloaded at the beginning. The LASP msi file must be in a share that is accessible. 

![softwareDeployment](https://user-images.githubusercontent.com/101422939/186027878-9ccacc8b-a34b-48a3-b153-717b3a73becd.png)

LAPS should be operational now. You may need to run 'gpupdate /force' on the endpoint, in this case lab-filesvr. To verify that LAPS is working I opened LAPS UI on my lab-ad server and searched for lab-filesvr. I can see the password and the password's expiration date. Then try to login using the Administrator account and this new password.

![laps](https://user-images.githubusercontent.com/101422939/186028381-3b2225e4-4cc5-48e7-b958-c8527fbaae8d.png)


### Managing local admin with LAPS