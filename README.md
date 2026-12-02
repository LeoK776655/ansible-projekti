# Automate NFS and Kerberos setup with Ansible

## Authors: Leo Kujanpää, Samuel Jukuri

### Table of contents

- [Prerequisites](#presiquites)
- [Project](#project)
- [Installation](#installation)
- [Sources](#sources)



This GitHub repository includes the necessary IaC to setup NFS and Kerberos on new servers. It will install the necessary packages and make sure everything is setup to be ready for use. This was made as a small project for Tero Karvinen's course on server management.

## Prerequisites

You need to have Ansible and Git installed on the computer you intend to run the playbook from.  
```
sudo apt update && sudo apt install git ansible
```
This project has been built around Debian 13 operating system. In theory it should work on Debian 12 and Ubuntu 22.04/24.04 but has not been tested. 

## Project 
- This project automates a secure network file sharing environment by combining NFSv4 and Kerberos.  
- **The realm** is the admin domain controlled by Kerberos. The realm is written in uppercase, in this project it is `LAB.EXAMPLE` which you can configure later.  
- Every user, host and network service that are in the realm must be defined as **principals**.  
- **Key Distribution Center** also known as KDC is the third party that manages authentication for the realm. In this setup the KDC will act as both the KDC and the NFS server.  

In this project the server `kdc.lab.example` hosts the Kerberos database and the shared folder, the client `client.lab.example` will mount the shared folder to `mnt/shared`. UFW will lock down the server so that only the clients private IP can reach the Kerberos `88, 749/tcp` and NFS `2049/tcp` ports.


## Installation

### Clone the repository
```
git clone https://github.com/LeoK776655/ansible-projekti.git
```
Move to the cloned directory
```
cd ansible-projekti
```


## Sources

NFS/Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/NFS/Kerberos  
Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/Kerberos#  
OneUpTime, How to Use Ansible to Configure Kerberos Authentication, 2026. Readable: https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-configure-kerberos-authentication/view  
Ubuntu, How to install a Kerberos server, 2026. Readable: https://ubuntu.com/server/docs/how-to/kerberos/install-a-kerberos-server/
Ubunut, Introduction to Kerberos, 2026. Readable: https://ubuntu.com/server/docs/explanation/intro-to/kerberos/
