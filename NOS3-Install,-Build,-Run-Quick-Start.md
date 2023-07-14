# Installing, Building, and Running NOS3

## Installing NOS3

On the host computer:
1.  Install [Oracle VirtualBox v6.1+](https://www.virtualbox.org)
2.  Install [Vagrant v2.2+](https://www.vagrantup.com)
3.  Install [Git 1.8+](https://git-scm.com/downloads)

### Clone
1.  Open a terminal and navigate to the desired location for the repository 
2.  Clone the repository in the terminal using `git clone https://github.com/nasa/nos3.git` 
3.  `cd nos3`
4.  `git checkout dev`
5.  Clone the submodules with `git submodule init` and `git submodule update`
### Provision 
1.  Run `vagrant up` and wait to return to a prompt
    * This can take anywhere from a few minutes to hours depending on internet speeds and host PC specs
    * **Important:** Internet access is **required** when installing
    * The VM may reboot multiple times in order to finish installing packages for you automatically, so wait for that prompt!
    * **Sometimes ansible does not seem to install and there is an error like "Could not get lock /var/lib/apt/lists/lock".  If this happens, run `vagrant provision` to install ansible and provision.**
2.  Vagrant will automatically load the virtual machine to Virtual Box, and it will be ready for use
3. Login to the **_nos3_** user using the password **_nos3123!_** and get to work!  (If needed, the **_vagrant_** user has password **_vagrant_**)

![image](https://github.com/nasa/nos3/assets/83376574/ace1f6d0-78b3-4e07-b7b7-46d3c9d7ea68)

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
    1.  In a terminal, navigate to the nos3 shared folder after the VM reboot above
    2.  Run `make`
![NOS3 Building](https://raw.githubusercontent.com/wiki/nasa/nos3/img/NOS3-Building.png)

## Running NOS3

In the NOS3 VM:

1.  In a terminal, navigate to the nos3 shared folder (created by Vagrant at `/home/nos3/Desktop/github-nos3` or created by you using the instructions above)
2.  Run `make launch` in the nos3 directory from the terminal
![image](https://github.com/nasa/nos3/assets/83376574/01196e66-1e57-47fe-b0e0-26f31fe84990)
3.  To exit the simulation, run `make stop` in the nos3 directory from the terminal
4.  To rebuild NOS3 from the repository baseline, first run `make clean` and then run `make`

## Running COSMOS

Once NOS3 is launched, the cFS flight software and the COSMOS _NOS3 Launcher_ will start.

![NOS3 COSMOS Launcher](https://raw.githubusercontent.com/wiki/nasa/nos3/img/NOS3-COSMOS-Launcher.png)

COSMOS may command cFS to send telemetry back to COSMOS by:
1.  From the _NOS3 Launcher_, open the COSMOS _Command and Telemetry Server_ and enter:
    1.  --config `nos3_cmd_tlm_server.txt`
    2.  --system `nos3_system.txt`
    3.  For the _MISSION_INT_ interface, the _Connected?_ attribute should read `true`
![COSMOS Command and Telemetry Server](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-CNT-Server.png)
2.  From the _NOS3 Launcher_, open the COSMOS _Command Sender_ under _Commanding and Scripting_ and enter:
    1.  In the _Command Sender Options_ Window:  --system `nos3_system.txt`
    2.  In the _Command Sender_ Window, select _Target_ to be `CFS`
    3.  Select _Command_ to be `TO_ENABLE_OUTPUT_CC`
    4.  Click `Send`
![COSMOS Command Sender, Enabling Telemetry](https://raw.githubusercontent.com/wiki/nasa/nos3/img/Command-Sender.png)
3.  Notice under the _COSMOS Command and Telemetry Server_ Window that the following data fields update:
    1.  `Bytes Tx` and `Cmd Pkts` should change from 0 to a positive number
    2.  `Bytes Rx` and `Tlm Pkts` should start counting up as telemetry is received
![COSMOS C&T Server, Bytes Transmitted and Received](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-CNT-BytesRx.png)
4.  From the _NOS3 Launcher_, open the COSMOS _Packet Viewer_ under _Telemetry_
    1.  In the _Packet Viewer Options_ Window:  --system `nos3_system.txt`
    2.  In the _Packet Viewer_ Window, select _Target_ to be `CFS`
    3.  Select _Packet_ to be `CFE_EVS_PACKET`
    4.  Scroll to see the _MESSAGE_ field live updates (line 16)
    5.  Telemetry packets may be viewed for other apps, once they are commanded to send telemetry
    6.  Application telemetry fields which are stale are displayed in fuscia
![COSMOS Packet Viewer, CFE_EVS_PACKET](https://raw.githubusercontent.com/wiki/nasa/nos3/img/COSMOS-PacketViewer.png)

### Reset 
1. To exit the simulation, run make stop in the nos3 directory from the terminal  
2. To build NOS3 from the repository baseline, first run make clean and then run make launch  
