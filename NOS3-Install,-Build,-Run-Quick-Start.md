# Quick Start to Installing, Building, and Running NOS3

## Installing NOS3

On the host computer:
1.  Install [Oracle VirtualBox v6.1+](https://www.virtualbox.org)
2.  Install [Vagrant v2.2+](https://www.vagrantup.com)
3.  Install [Git 1.8+](https://git-scm.com/downloads)
4.  Clone the repository `git clone https://github.com/nasa/nos3.git`
5.  `cd nos3`
6.  `git checkout dev`
7.  Clone the submodules with `git submodule init` and `git submodule update`
8.  Run `vagrant up` and wait to return to a prompt
    * This can take anywhere from a few minutes to hours depending on internet speeds and host PC specs
    * The VM may reboot multiple times in order to finish installing packages for you automatically, so wait for that prompt!
    * **Sometimes ansible does not seem to install and there is an error like "Could not get lock /var/lib/apt/lists/lock".  If this happens, run `vagrant provision` to install ansible and provision.**
9.  Vagrant will automatically load the virtual machine to Virtual Box, and it will be ready for use
10. Login to the **_nos3_** user using the password **_nos3123!_** and get to work!  (If needed, the **_vagrant_** user has password **_vagrant_**)

![NOS3 Desktop](https://raw.githubusercontent.com/wiki/nasa/nos3/img/NOS3-Desktop.png)

## Building NOS3

Log in to the NOS3 VM, username / password : `nos3` / `nos3123!`

1.  Access the nos3 repository on the host machine.  (This may already be done if you do `vagrant up`.  Vagrant mounts the nos3 repository in the VM at `/home/nos3/Desktop/github-nos3`.)  From the guest VM:
    1.  Add Virtual Box Guest Additions:
        1.  Go to Virtual Box menu -> Devices -> Insert Guest Additions CD image...
        2.  Click `Run` in the resulting dialog box
    2.  Add a shared folder with the nos3 repository code:
        1.  Go to Virtual Box menu -> Devices -> Shared Folders -> Shared Folders Settings...
        2.  Add a new Shared Folder (folder with + sign) and select the location of the nos3 repository on the host
        3.  Check `Auto-mount` and `Make Permanent`
        4.  Reboot the VM
2.  Build the NOS3 software
    1.  Navigate to the nos3 shared folder after the VM reboot above
    2.  Run `make`

## Running NOS3

In the NOS3 VM:

1.  Navigate to the nos3 shared folder (created by Vagrant at `/home/nos3/Desktop/github-nos3` or created by you using the instructions above)
2.  Run `make launch` in the nos3 directory from the terminal
![NOS3 Running](https://raw.githubusercontent.com/wiki/nasa/nos3/img/NOS3-Running.png)
3.  To exit the simulation, run `make stop` in the nos3 directory from the terminal
4.  To rebuild NOS3 from the repository baseline, first run `make clean` and then run `make`

## Running COSMOS