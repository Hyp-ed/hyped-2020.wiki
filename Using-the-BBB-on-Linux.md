# Using the BeagleBone Black on Linux:

**Note:** To connect to the BeagleBone from your computer the BeagleBone must have its operating system installed already. If this is not the case then please follow the guide for that first before continuing.

To compile your project onto the BeagleBone, you will need to learn how to connect the BBB to your computer and mount the BBB file system onto your computer as well. At the end of this guide, there are instructions for adding aliases (basically shortcuts) to avoid typing out command line functions repeatedly. 

## Summary of the guide:

- User: `hyped`

- Password: `spacex`

- BeagleBone IP Address on Linux: `192.168.7.2`

To connect via ssh:

```bash
$ ssh hyped@192.168.7.2
```

To mount the BeagleBone:

```bash
$ sshfs hyped@192.168.7.2: /own_mount_point/
```

To safely unmount:

```bash
$ fusermount -uz /own_mount_point/
```



## Step 1: SSH

To begin with connect the BeagleBone to your computer using the USB cable. This should cause the BeagleBone to power on and for a bunch of lights to flash. It may take a couple of minutes for your computer to detect that it is connected. 

To communicate with the BeagleBone from your laptop we will use SSH. If SSH is not installed on your computer you can install it by running the following command (for ubuntu or similar distros) in your terminal: 

```bash
$ sudo apt-get install ssh
```

With SSH installed we can connect to the BeagleBone by opening terminal and running the _ssh_ command. _ssh_ has the following syntax:

```bash
$ ssh user@address
```

In our case the _user_ is _hyped_ and the _address_ is the IP address of the BeagleBone: _192.168.7.2_ 

So your command should look like this:

```bash
$ ssh hyped@192.168.7.2
```

You should then be prompted to enter a password, which for the user hyped is: _spacex_

If this is your first time connecting to the BeagleBone you should get a warning message which is normal, just continue and your computer should be connected.

If you get some other output saying that you can't connect to the BeagleBone then see the **Troubleshooting** heading below.

## Step 2: Mounting the file system

To edit and copy files across more easily you can mount the BeagleBone's file system on your computer.

To do this open a new terminal (on your computer, not connected to the BeagleBone) and decide where you want to put the BeagleBone. For example on my computer it is in: _/home/iain/hyped/BeagleBone/_

You will want to create a directory/folder to hold the mounted file system. Change directory to where you want it to be. For example on my computer:

```bash
$ cd /home/iain/hyped
```

Then create the directory:

```bash
$ mkdir BeagleBone
```

Once you have that done you can use the _sshfs_ command to mount the BeagleBone to this directory. If _sshfs_ is not installed on your computer you will need to install it using the same command used to install ssh (just replace _ssh_ with _sshfs_). The syntax for _sshfs_ is as follows: 

```bash
$ sshfs user@address: /own_mount_point/
```

So I would run:

```bash
$ sshfs hyped@192.168.7.2: /home/iain/hyped/BeagleBone/
```

After entering the password you should not get any other output. You can now edit and view the files in your own text editor like you would files on your own computer as well as drag and drop files onto the BeagleBone.

If you get other output saying that you can't connect to the BeagleBone then see the **Troubleshooting** heading below.

**Note:** The mount point must be either the absolute file path to the directory in which you want to mount the BeagleBone or the relative file path from your current directory.

**Note:** Remember that the files that you mounted are still only stored on the BeagleBone and not on your computer so as soon as you power off the BeagleBone the files that were mounted there will disappear.



## Step 3: Unmounting the BeagleBone

To safely disconnect the BeagleBone don't unplug it right away. If you have mounted its file system then you can run the following command to safely disconnect it:

```bash
$ fusermount -uz /own_mount_point/
```

Then press the labelled power button above the usb cable to turn it off before unplugging.



## Troubleshooting:

If you have connected to a different BeagleBone before and try connecting again your computer might not let you. 

The solution for this is to enter the following command in the terminal:

```bash
$ ssh-keygen -R 192.168.7.2
```

This will reset your computer's memory of previous devices at that IP address and allow the connection to the new device.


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
BBB=192.168.7.2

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
7. The output should be `192.168.7.2`. If not, type the following command to source the `.bash_profile` script:
```
$ source ~/.bash_profile
```
8. Congratulations! You have successfully shortcut commands for the BBB. Next time you connect to the BBB, use `sshclean`, `sshBBB`, and `sshfsBBB` instead of their longer, equivalent commands you learned above.
 
