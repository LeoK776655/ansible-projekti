# Automate NFS and Kerberos setup with Ansible

## Authors: Leo Kujanpää, Samuel Jukuri

## Project 
The playbook will create a default Linux user called `sj` on both hosts. It sets `sj` as the owner of the `nfs_server` role and owner of the shared folder. Ansible will also create the Kerberos principals `sj` and `sj/admin` using `kadmin`.

If you wish to change to a different username change `sj` in the `user`, `nfs_server`, `kerberos_server` and `kerberos_client` roles to a desired outcome before running the playbook.

- This project automates a secure network file sharing environment by combining NFSv4 and Kerberos.  
- **The realm** is the admin domain controlled by Kerberos. The realm is written in uppercase, in this project it is `LAB.EXAMPLE` which you can configure later.  
- Every user, host and network service that are in the realm must be defined as **principals**.  
- **Key Distribution Center** also known as KDC is the third party that manages authentication for the realm. In this setup the KDC will act as both the KDC and the NFS server.  

In this project the server `kdc.lab.example` hosts the Kerberos database and the shared folder, the client `client.lab.example` will mount the shared folder to `/mnt/shared`. UFW will lock down the server so that only the clients private IP can reach the Kerberos `88, 749/tcp` and NFS `2049/tcp` ports. Kerberos uses both TCP and UDP.


### Table of contents

- [Prerequisites](#prerequisites)
- [Project](#project)
- [Installation](#installation)
- [Verification](#verification)
- [Sources](#sources)


This GitHub repository includes the necessary IaC to setup NFS and Kerberos on new servers. It will install the necessary packages and make sure everything is setup to be ready for use. This was made as a small project for Tero Karvinen's course on server management.

## Prerequisites

You need to have Ansible and Git installed on the computer you intend to run the playbook from.  
```
sudo apt update && sudo apt install git ansible
```
This project has been built around Debian 13 operating system. In theory it should work on Debian 12 and Ubuntu 22.04/24.04 but has not been tested. 

## Project 
The playbook will create a default Linux user called `sj` on both hosts. It sets `sj` as the owner of the `nfs_server` role and owner of the shared folder. Ansible will also create the Kerberos principals `sj` and `sj/admin` using `kadmin`.

If you wish to change to a different username change `sj` in the `user`, `nfs_server`, `kerberos_server` and `kerberos_client` roles to a desired outcome before running the playbook.

- This project automates a secure network file sharing environment by combining NFSv4 and Kerberos.  
- **The realm** is the admin domain controlled by Kerberos. The realm is written in uppercase, in this project it is `LAB.EXAMPLE` which you can configure later.  
- Every user, host and network service that are in the realm must be defined as **principals**.  
- **Key Distribution Center** also known as KDC is the third party that manages authentication for the realm. In this setup the KDC will act as both the KDC and the NFS server.  

In this project the server `kdc.lab.example` hosts the Kerberos database and the shared folder, the client `client.lab.example` will mount the shared folder to `/mnt/shared`. UFW will lock down the server so that only the clients private IP can reach the Kerberos `88, 749/tcp` and NFS `2049/tcp` ports. Kerberos uses both TCP and UDP.

## Structure

![structure](images/projekti_rakenne.png)

## Installation

### Clone the repository
```
git clone https://github.com/LeoK776655/ansible-projekti.git
```
Move to the cloned directory. We will do all the work from this directory.
```
cd ansible-projekti
```
### Generate SSH

the `user` role expects a public key named `~/.ssh/kerberos_key.pub`. Generate it and check that your root SSH key is authorized on both target servers.
```
ssh-keygen -f ~/.ssh/kerberos_key
```
### Configure `host.ini`

The next step is to configure the `host.ini` file.

```
nano host.ini
```

![hostini](images/projekti_host.ini_example.png)

You should be able to figure out what to put where from the image on top.

### Create your own `passwords.yml`
The projects own `passwords.yml` is encrypted with Ansible Vault. Because you do not know the password you have to remove the file and create your own.
```
rm passwords.yml
ansible-vault create passwords.yml
```
*Note that the new passwords.yml file will be opened with the editor Vi. You can change the editor by putting `EDITOR=example` before any command.*

Below you can see what the `passwords.yml` files contents should look like.

![passwordsYAML](images/projekti_ansiblevault_password.png)

### Running the playbook
Make sure the SSH key you generated earlier is passed onto the playbook before trying to run it.
```
ansible-playbook --private-key ~/.ssh/kerberos_key --ask-vault-pass site.yml
```

## Verification
This test was run using 2 different virtual machines. Test results are the same if done in a cloud environment.

### Log in to client

Log in to the client server and switch to the newly created user `sj`.
```
ssh -i ~/.ssh/kerberos_key ansam@YOUR_CLIENT_PUBLIC_IP
sudo su - sj
```
### Test Kerberos

First we test that Kerberos is active. We will try to see the shared folder without a Kerberos ticket, access should be denied.
```
ls /mnt/shared
```
You should not have permission to see it. Results in the image below.

![noticket](images/projekti_noticket.png)

### Request a Kerberos ticket and verify it
First you have to initialize `sj` to Kerberos
```
kinit sj
```
It will ask you for the password you setup earlier to `passwords.yml`. More specifically the `user_password`.  
Check if you have gotten a valid Kerberos ticket.
```
klist
```
![kinietc](images/projekti_kinitetc.png)

### Verify NFS mount and write access
We will create an empty test file to the shared folder to test write access.
```
touch /mnt/shared/testfile
```
And after we will check if the file has been created to the shared folder.
```
ls -l /mnt/shared
```
It should be there, as seen in the picture below.

![testfile](images/projekti_testfile.png)


### With the verification tests done you should be all setup.
 

## Sources

NFS/Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/NFS/Kerberos  
Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/Kerberos#  
OneUpTime, How to Use Ansible to Configure Kerberos Authentication, 2026. Readable: https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-configure-kerberos-authentication/view  
Ubuntu, How to install a Kerberos server, 2026. Readable: https://ubuntu.com/server/docs/how-to/kerberos/install-a-kerberos-server/
Ubuntu, Introduction to Kerberos, 2026. Readable: https://ubuntu.com/server/docs/explanation/intro-to/kerberos/
