# Using the BeagleBone Black on Linux:

**Note:** To connect to the BeagleBone from your computer the BeagleBone must have its operating system installed already. If this is not the case then please follow the guide for that first before continuing.

To compile your project onto the BeagleBone, you will need to learn how to [connect the BBB](#step-1-ssh) to your computer and [mount the BBB file system onto your computer](#step-2-mounting-the-file-system) as well. At the end of this guide, there are instructions for adding aliases (basically shortcuts) to avoid typing out command line functions repeatedly. 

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

If you get some other output saying that you can't connect to the BeagleBone then see the [Troubleshooting](#troubleshooting) section below.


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

If you get other output saying that you can't connect to the BeagleBone then see the [Troubleshooting](#troubleshooting) section below.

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


## Saving yourself some typing
- Typing in these commands is a pain when you need to use the BBB repeatedly. This section will teach you how to set up your computer to much simplify the various commands of this guide. There are two main options: _bash aliases_ and _ssh config file_.

### Setting up bash aliases

1. Open a new terminal and navigate to your home directory:
```bash
$ cd
```
2. Type the command `ls -a` and a list of files will appear. There should be a file called `.bashrc`. Open that file in terminal with nano:
```bash
$ ls -a
$ nano .bashrc
```
3. Within this script, type the following lines below the preexisting text. Make sure to replace **<insert_path_here>** with the path to the mount directory you created earlier.
```bash
BBB=192.168.7.2

alias sshclean="ssh-keygen -R $BBB"
alias sshBBB="ssh hyped@$BBB"
alias sshfsBBB="sshfs hyped@$BBB: <insert_path_here>/mount"
```
4. To exit nano, press Ctrl+X, then hit enter twice when prompted to save the script
5. You need to make sure the script is sourced in terminal. To test this, close the terminal window and open a new terminal window to its home directory.
6. Type the following command to see if it is sourced:
```bash
$ echo $BBB
```
7. The output should be `192.168.7.2`. If not, type the following command to source the `.bashrc` script:
```bash
$ source ~/.bashrc
```
8. Congratulations! You have successfully shortcut commands for the BBB. Next time you connect to the BBB, use `sshclean`, `sshBBB`, and `sshfsBBB` instead of their longer, equivalent commands you learned above.
 
### SSH config

This method is more versatile than the aliases. A simple one-time setup will simplify all your future `ssh`, `sshfs` and `scp` commands. (You might still want to set up the `sshclean` alias above as that is not covered by this method.
1. Make sure you have the `~/.ssh/config` file withe the correct file permissions. For the `.ssh` directory, you should see `drwx------` (`700`) and for the `config` file, you should have `-rw-------` (`600`). SSH is picky about the permissions.
    1. Run `ls -al ~` to check if you have the `.ssh` directory and what permissions does it have.
    2. If you don't have the `.ssh` directory, create it:
    ```bash
    $ cd ~
    $ mkdir .ssh
    ```
    3. If the permissions are incorrect (will be if you just created it), fix them:
    ```bash
    $ cd ~
    $ chmod 700 .ssh
    ```
    4. To create the `config` file, run `touch ~/.ssh/config`
    5. To set the correct permissions, run `chmod 600 ~/.ssh/config`
2. Open the `~/.ssh/config` file in a text editor and add the following to it: (You can replace `bbb` by any name you like.)
```
Host bbb
    User hyped
    HostName 192.168.7.2
```
3. Done! Now you can, for example:
    * ssh into the BBB: `ssh bbb`
    * mount the BBB file system: `sshfs bbb: /own_mount_point/`
    * copy a file from your PC to the BBB (without mounting): `scp ~/Documents/hello.txt bbb:~/Documents/`
    * create an SSH tunnel: `ssh -L8888:localhost:8888 bbb`
4. The config file is quite powerful and especially useful for more complicated setups. If you wonder about use cases not detailed here, Google is your friend. You can also check out [a list](https://www.ssh.com/ssh/config/#:~:text=The%20ssh%20program%20on%20a,user%2Dspecific%20configuration%20file%20~%2F.) of the different options available in the config file. Among other things, you can configure passing through a gateway server (very useful for DICE) or using a non-default port or ssh key. There is also some basic support for wildcards so you don't need to duplicate entries for hosts with similar configs.