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

# Raspberry PI 2 - Ubuntu 14.04

### Boot in TextMode (No User Interface)

If you are using lightdm as a login manager it can be prevented from loading by disabling it.

You can use an override:

`sudo bash -c 'echo "manual" >> /etc/init/lightdm.override'`
And to start lightdm on command:

`sudo start lightdm`
To restore your system so that lightdm is always started on boot:

`sudo rm /etc/init/lightdm.override`


### Autologin in TextMode

Automatic login without username/password in text mode:

Add  -a <your-user-name> to the line:

`exec /sbin/getty -8 38400 tty1`

in file /etc/init/tty1.conf

For example, auto login with user meilin:

`exec /sbin/getty -8 38400 tty1 -a parloma`

/etc/init/tty1.conf is the upstart job that runs at the appropriate time to start the terminal session on tty1. Adding the -a option tells getty to call the login program with the -f option to sign that user in, bypassing the user prompt from getty and the password prompt from login.

