Created: 1/25/16
Last updated: 1/25/16

### Getting the ISO
To get the ISO file from the lab computer to your own, you will need to use the `scp` command.  This command will perform a 'secure copy' over SSH from a remote machine to yours (or vice versa).

From any UNIX-like terminal, you may type the following command to begin downloading the ~64 GB ISO:

**WARNING: Don't try this off campus!  It will be awful.  A wired connection is recommended**

`scp user@atlas4:/home/luc/Public/376-drive-64gb.iso .`

**If you don't have a 64GB USB 3.0 flash drive to use, [get one](http://www.amazon.com/PNY-Turbo-64GB-Flash-Drive/dp/B00FDUHDAC/ref=sr_1_5?ie=UTF8&qid=1453770535&sr=8-5&keywords=64GB+USB+3.0).  If you can't get one, let the TA know.**

You will then be asked for a password.  This is the generic "lab computer password".  It should have been mentioned in class or via email.  The process of downloading the ISO will take a very long time, even over Case's network.  

#### Important
It is **not recommended** to even attempt this file transfer over a non campus network.  It will simply take too long.  If you do not have any realistic way of downloading the ISO while on campus or in campus-networked housing, please email the TA.

### Copying the ISO to a flash drive
The easiest way of copying the ISO to a flash drive is to use the `dd` command.  To do this, you will need to put in a flash drive that is recognized by a UNIX-like terminal.  
 - On **OSX**, you can type `diskutil list` before and after putting your flash drive into a USB port to figure out the disk name.  It should be something like `/dev/diskN`.  (Where N is a number)
 - On **Ubuntu**, you can type `sudo fdisk -l` to list your disks.  Do this before and after putting your flash drive into the USB port to identify the correct disk.  It should be something like `/dev/sdX`.  (Where X is a letter)
 - On **Windows**, I have no idea how to do it.  Use a Jennings computer or some Google-fu.  Sorry.

Once you have identified your target disk, in a UNIX-like terminal, you may run the command:
 - On **OSX** from the directory containing the ISO: `sudo dd if=376-drive-64gb.iso of=/dev/diskN` (Where N is the number you identified earlier) 
 - On **Ubuntu** from the directory containing the ISO: `sudo dd if=376-drive-64gb.iso of=/dev/sdX` (Where X is the letter you identified earlier) 
 - On **Windows**: No idea.  Let me know if you find something that works.

This process will also take a long time.  Be patient!

### Booting from your fancy new drive
Once the DD has finished, you can restart your computer, and either access your boot menu (usually F8) or change your BIOS boot order to consider booting from USB Drives first.  If you have a machine that was made for Windows 8 or above, you may need to turn off "Safe Boot" for the USB drive to work.  Consult your motherboard's or laptop's user guide for that.  (It's somewhere in the BIOS).