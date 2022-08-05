Welcome to the openbox-config wiki!

# How to setup `unstable` debian edition
1. Download debian daily mini.iso from [link](https://d-i.debian.org/daily-images/amd64/daily/netboot/)
2. Install using `advanced mode` and select `unstable` edition
    - Deselect `ALL` desktop environments
3. reboot the latest install and log in at command line

## Step by step guide with screenshots

![image](https://user-images.githubusercontent.com/15974333/183000409-8ab89720-0e50-4516-8ccd-a7cb399c44de.png)

![image](https://user-images.githubusercontent.com/15974333/183000565-1ecc9ef4-9fbe-491a-9655-075a24c73b79.png)

![image](https://user-images.githubusercontent.com/15974333/183000647-6fc1710e-5736-45db-9bcc-c2ffcfed3997.png)

![image](https://user-images.githubusercontent.com/15974333/183000716-c8a13387-44c9-4353-b3fc-b8ce3fa57784.png)

![image](https://user-images.githubusercontent.com/15974333/183000780-6e217ae9-d1b5-4f5f-9080-8f573f795eaa.png)

![image](https://user-images.githubusercontent.com/15974333/183000841-5a68db85-8f43-4a6e-827f-3c5c3667b5b6.png)

![image](https://user-images.githubusercontent.com/15974333/183000895-01696cd5-271c-4bd8-8c9b-8c10f197c228.png)

![image](https://user-images.githubusercontent.com/15974333/183000972-e4532220-2d28-4aab-8913-72cce30f413f.png)

![image](https://user-images.githubusercontent.com/15974333/183001013-93bbbb33-572b-4541-856f-2c8b23e2f00c.png)

![image](https://user-images.githubusercontent.com/15974333/183001067-f55ea614-e593-47e7-a191-d79564c07b0c.png)

![image](https://user-images.githubusercontent.com/15974333/183001137-cd663e3d-5e8b-488f-90e0-3ff3bb59f561.png)








# `sudo` issues

## - `sudo` not found
1. login to root using `su -`
2. install sudo using `apt install sudo`
3. `exit` the root shell

## - user not in `sudoers` file
1. `sudo visudo`
2. `username  ALL=(ALL) ALL` #replace username with your userid
3. `exit`

# installation 

## - `openbox` and related packages
1. `sudo apt install openbox obconf lightdm nitrogen tint2 dmenu menu lxappearance synaptic gnome-backgrounds mate-backgrounds xorg terminator pcmanfm gsimplecal chromium pasystray ncdu nm-tray flameshot git`
2. mkdir `Downloads` and `projects`
3. create `~/.config/openbox/autostart.sh`

## - `obmenu-generator` 

Repository [Link](https://github.com/trizen/obmenu-generator)
1. `cd ~/projects`
2. `git clone https://github.com/trizen/obmenu-generator.git`
3. `cd ~/projects/obmenu-generator`
4. `cp schema.pl ~/.config/obmenu-generator/`
5. `cpan Linux::DesktopFiles`
6. `cpan File::DesktopEntry`
7. `./obmenu-generator -p -i -c`


 
