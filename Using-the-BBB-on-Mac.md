# Using the BBB on Mac

**Note:** To connect to the BeagleBone from your computer the BeagleBone must have its operating system installed already. If this is not the case then please follow the guide for that first before continuing.

To compile your project onto the BeagleBone, you will need to learn how to connect the BBB to your Mac and mount the BBB file system onto your Mac as well. At the end of this guide, there are instructions for adding aliases (basically shortcuts) to avoid typing out command line functions repeatedly. Also, check out the guide on using the [crosscompiler here](https://github.com/Hyp-ed/hyped-2020/wiki/Using-the-Mac-crosscompiler-for-the-BBB) to make compiling easier and faster.

## Connecting to the BBB via SSH
- Username: `hyped`
- Password: `spacex`
- BeagleBone IP Address on Linux: `192.168.6.2`

1. Macs come preinstalled with SSH, but its default setting is disabled. To ensure it is enabled, run the following command in the command line.
```
$ sudo systemsetup -setremotelogin on
```
2. Connect the BBB via USB and allow ample time for your Mac to recognize the BBB. You can check this by opening *Finder* and waiting for *BEAGLEBONE_BLACK* to appear on the side.
3. In a new terminal window, type the following command:
```
$ ssh hyped@192.168.6.2
```
4. You will be prompted to type in the hyped password, which is `spacex`. If you are prompted
with an error message (something along the lines of "SOMEONE TRIED TO BREAK INTO THE SYSTEM"), continue with the following step.
5. Type the following command to sshclean:
```
$ ssh-keygen -R 192.168.6.2
```
6. Repeat steps 3 and 4.
7. If there is still an error or the password you typed is not accepted, please give the BBB to member of the sensors team to reconfigure the BBB.

## Mounting the BBB
- You will be mounting the BBB file system onto your Mac, which will allow you to move the project directory and other various files onto the BBB.
- WARNING: when running and debugging the project on the BBB (when mounted), be aware which files you are editing as files edited on the BBB will be lost when turned off.

To do this open a new terminal (on your computer, not connected to the BeagleBone) and decide where you want to put the BeagleBone. For example on my computer it is in: `/home/iain/hyped/BeagleBone/`

You will want to create a directory/folder to hold the mounted file system. Change directory to where you want it to be. For example on my computer:

```bash
$ cd /home/iain/hyped
```

Then create the directory:

```bash
$ mkdir BeagleBone
```

Once you have that done you can use the `sshfs` command to mount the BeagleBone to this directory. If `sshfs` is not installed on your computer you will need to install it. The easiest way is to use [Homebrew](https://brew.sh): ```$ brew install sshfs```. If you don't have Hombrew, install it asap, since it's by far the best and easiest way to install packages on a mac (not just for HYPED things!).

The syntax for `sshfs` is as follows: 

```bash
$ sshfs user@address: /own_mount_point/
```

So I would run:

```bash
$ sshfs hyped@192.168.6.2: /home/iain/hyped/BeagleBone/
```

After entering the password you should not get any other output. You can now edit and view the files in your own text editor like you would files on your own computer as well as drag and drop files onto the BeagleBone.

**Note:** The mount point must be either the absolute file path to the directory in which you want to mount the BeagleBone or the relative file path from your current directory.

**Note:** Remember that the files that you mounted are still only stored on the BeagleBone and not on your computer so as soon as you power off the BeagleBone the files that were mounted there will disappear.

## Unmounting the BBB

To safely disconnect the BeagleBone don't unplug it right away. If you have mounted its file system then you can run the following command to safely disconnect it:

```bash
$ diskutil unmount force <path_to_mount_point>
```

Then press the labelled power button above the usb cable to turn it off before unplugging.



## Setting up aliases
- Typing in these commands is a pain when you need to use the BBB repeatedly. This section will teach you how to manipulate bash script on your Mac to save these various commands of this guide to your Mac.
 1. Open a new terminal and navigate to your home directory:
```
$ cd
```
2. Type the command `ls -a` and a list of files will appear. There should be a file called `.bash_profile`. Open that file in terminal with nano:
```
$ ls -a
$ nano .bash_profile
```
3. Within this script, type the following lines below the preexisting text. Make sure to replace *<insert_path_here>* with the path to the mount directory you created earlier.
```
BBB=192.168.6.2

alias sshclean="ssh-keygen -R $BBB"
alias sshBBB="ssh hyped@$BBB"
alias sshfsBBB="sshfs hyped@$BBB: <insert_path_here>/mount"
```
4. To exit nano, press command+x, then hit enter twice when prompted to save the script
5. You need to make sure the script is sourced in terminal. To test this, close the terminal window and open a new terminal window to its home directory.
6. Type the following command to if it is sourced:
```
$ echo $BBB
```
7. The output should be `192.168.6.2`. If not, type the following command to source the `.bash_profile` script:
```
$ source ~/.bash_profile
```
8. Congratulations! You have successfully shortcut commands for the BBB. Next time you connect to the BBB, use `sshclean`, `sshBBB`, and `sshfsBBB` instead of their longer, equivalent commands you learned above.
 
## Connecting to the internet on the beaglebone

Check this link out -> https://superuser.com/a/1164628