This page documents the procedures for getting PhotonVision up and running using a co-processor model running Ubuntu. This arrangement has been selected so that we can handle multiple cameras simultaneously. For the 2023 season, we are using a MiniPC with a partitioned drive and installing Ubuntu 22.04 (LTS version and standard for FRC 2023).

## Installing Ubuntu

1. Partition sizing
> * Size the main Windows partition to make room for the Ubuntu install using DiskManager
> * Don't create a partition for Ubuntu. Let Ubuntu's installation process do this for you.
> * If you are re-installing Ubuntu, use Windows DiskManager to clean away the partitions created by the previous install. Make sure you don't delete the main Windows partition, the recovery partition, or the EFI System partition.
> > * You can access Windows Disk Management by right-clicking on "This PC" to open the computer management console.
2. Prepare a bootable USB drive
> * Download the .iso image file for the latest stable release of Debian ([11.6 amd64 netinst image](https://www.debian.org/releases/bullseye/debian-installer/) used as of this writing)
> * Download [Rufus](https://rufus.ie/en/) to create a bootable USB with the .iso file as described [on the wiki installation page](https://wiki.debian.org/DebianInstall)
> * Before burning the image, if necessary, reformat the USB drive to FAT32.
> * Create the bootable drive using Rufus, making sure to select the "DD" writing mode.
3. Prepare the non-free firmware
> * Download the [non-free firmware](https://cdimage.debian.org/cdimage/unofficial/non-free/firmware) (using [bullseye, version 11.6](https://cdimage.debian.org/cdimage/unofficial/non-free/firmware/bullseye/11.6.0/) as of this writing)
> * You will use a separate USB drive for the firmware. Before copying the files, if necessary, reformat the USB drive to FAT32.
> * Move the firmware zip to the USB drive and unpack it. Make sure that the unpacked files (e.g., *.deb) are all in a directory named "firmware"
4. Run the Debian installation process
> * Insert the bootable USB drive with the Debian image, and start the MiniPC.
> * Use the "delete" key at startup to enter BIOS
> * Change the boot order so that the bootable USB drive is in the first position, and then select "Save and Exit"
> * When the installation process loads, select the graphical install and proceed forward using the defaults.
> * When you are prompted to provide non-free firmware, insert the firmware USB and continue. **DO NOT remove the image USB** to do this step.  Recommended use of the 3 USB ports is as follows: Image USB, keyboard, and firmware USB.
> * When setting up the user accounts, create a user account named "team1731" and use the standard team password for both the root and team1731 accounts.


**A note regarding wifi firmware:**

During one installation of Debian, the Wifi firmware was not installed as part of the initial install process. If this happens, you can install the Wifi firmware after the fact by doing the following:
> * Copy the *.deb file that begins with "firmware-iwlwifi" from the downloaded non-free firmware USB to the Downloads directory.
> * Open up the console and move to the Downloads directory and run the command: dpkg -i *.deb
> * Allow the installation to complete and the reboot the PC.



## Installing PhotonVision

1. Read the PhotonVision docs for a [Debian-base co-processor installation](https://docs.photonvision.org/en/latest/docs/getting-started/installation/sw_install/other-coprocessors.html)
2. Run the installation
> * Open up the console
> * Run the commands listed in the docs to: download the install.sh file and make it executable, run it, and reboot the system.
3. Verifying the installation
> * After running the installation process and rebooting you should see that photonvision.service is running


## Loading the PhotonVision Dashboard
TBD