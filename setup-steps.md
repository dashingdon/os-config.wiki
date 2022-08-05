
## - manual steps
1. `cd $HOME`
2. create `mkdir projects`
3. `sudo apt install git openbox lightdm terminator xorg dkms build-essential`
4. 'lsblk' # to find virtualbox guest addition cd
5. `sudo mount /dev/sr0 /media/cdrom0` manually mount the cd drive to install virtualbox guest additions
6. // TOD GITHUB SETUP FOR PRIVATE REPO //
5. `git clone https://github.com/dashingdon/os-config.git` #currently set to private. needs login

## - `openbox` and related packages
1. `sudo apt install obconf nitrogen tint2 dmenu menu lxappearance synaptic gnome-backgrounds mate-backgrounds pcmanfm gsimplecal chromium pasystray ncdu nm-tray flameshot git`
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


 