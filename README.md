# Automate NFS and Kerberos setup with Ansible

## Authors: Leo Kujanpää, Samuel Jukuri

### Table of contents

- [Presiquites](#presiquites)
- [Project](#project)
- [Installation](#installation)
- [Sources](#sources)



This GitHub repository includes the necessary IaC to setup NFS and Kerberos on new servers. It will install the necessary packages and make sure everything is setup to be ready for use. This was made as a small project for Tero Karvinen's course on server management.

## Presiquites

You need to have Ansible installed on the computer you intend to run the playbook from.  
```
sudo apt update && sudo apt install ansible
```
This project has been built around Debian 13 operating system. In theory it should work on Debian 12 and Ubuntu 22.04/24.04 but has not been tested. 

## Project 

## Installation

## Sources

NFS/Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/NFS/Kerberos  
Kerberos, ArchWiki, 2026. Readable: https://wiki.archlinux.org/title/Kerberos#  
OneUpTime, How to Use Ansible to Configure Kerberos Authentication, 2026. Readable: https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-configure-kerberos-authentication/view  
Ubuntu, How to install a Kerberos server, 2026. Readable: https://ubuntu.com/server/docs/how-to/kerberos/install-a-kerberos-server/
