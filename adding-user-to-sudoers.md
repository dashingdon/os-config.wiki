## `sudo` not found
1. login to root using `su -`
2. install sudo using `apt install sudo`
3. `exit` the root shell

## user not in `sudoers` file
1. `sudo visudo`
2. `username  ALL=(ALL) ALL` #replace username with your userid
3. `exit`

### test