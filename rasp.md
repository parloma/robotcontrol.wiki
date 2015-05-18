# Raspberry Pi Setup

## Set an hostname to the raspberry

`
sudo apt-get update && sudo apt-get install avahi-daemon
`

The next step is to change the hostname of your RasPi into something more printer specific (e.g. <raspname>) via editing the files etc/hostname and the etc/hosts on your RasPi. Change the default name into <raspname> in the hostname-file via
`sudo nano /etc/hostname`

and do the same (here change the name behind the 127.0.1.1 into <raspname>) in the hosts-file via

`sudo nano /etc/hosts`

Now restart your RasPi via

`sudo reboot.`

Note you can use this too, when you want to ssh into your RasPi:

`ssh <username>@<raspname>.local.`

