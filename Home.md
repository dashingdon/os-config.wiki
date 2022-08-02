Welcome to the openbox-config wiki!

# How to setup `unstable` debian edition
1. Download debian daily mini.iso from [link](https://d-i.debian.org/daily-images/amd64/daily/netboot/)
2. Install using `advanced mode` and select `unstable` edition
    - Deselect `ALL` desktop environments
3. reboot the latest install and log in at command line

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


 
