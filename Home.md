Welcome to the openbox-config wiki!

# - How to setup `unstable` debian edition [ cutting edge ] 
1. Download debian daily mini.iso from [link](https://d-i.debian.org/daily-images/amd64/daily/netboot/)
2. Install using `advanced mode` and select `unstable` edition
    - Deselect `ALL` desktop environments
3. reboot the latest install and log in at command line

# - `sudo` issues

## - `sudo` not found
1. login to root using `su -`
2. install sudo using `apt install sudo`
3. `exit` the root shell

## - user not in `sudoers` file
1. `sudo visudo`
2. `username  ALL=(ALL) ALL` #replace username with your userid
3. `exit`
