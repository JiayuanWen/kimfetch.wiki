[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)

# Before Continuing
* Some steps diverge into two. You only have to follow one base on your scenario.
  * Steps labeled "a" denote steps to follow if your OS is installed on a Virtual Machine (VM).
  * Steps labeled "b" denote steps to follow if your OS is installed on a physical machine (PC). 
* If you installed Red Star OS on a PC, you need a second PC and a USB flash drive to do the work; If you installed Red Star OS on a VM, do the work on your host system.

# Step 1:
### Step 1a (VM):
Download the script iso from [here](https://github.com/JiayuanWen/kimfetch/releases/latest) and save it somewhere convenient.

### Step 1b (PC):
Plug in your USB drive, download the script file from [here](https://github.com/JiayuanWen/kimfetch/releases/latest) and save it to your USB drive.

# Step 2:
### Step 2a (VM):
Boot up your Red Star OS, login, then detach control from your VM (VirtualBox is Left Ctrl, VMware is Ctrl + Alt). Mount kimfetch.iso to your VM. Screenshots below shows how to do it for VirtualBox 7.0.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/3a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/3a-2.jpg)

### Step 2b (PC):
Boot up your Red Star and login. Then, plug in your USB drive.

# Step 3:
Make sure an icon shows up on your desktop. If system prompt whether to open it, ignore & close it. 

Open up the terminal. The location is shown in screenshot:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-2.jpg)

You may drag the icon to the bottom menu bar to create a shortcut.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-extra.gif)

# Step 4:
Navigate to your iso (or USB drive if you're installing from that):
``` bash
cd /media/kimfetch
```
If location doesn't exist, it's likely at `/mnt`:
``` bash
cd /mnt/kimfetch
```

Copy the kimfetch file to your home directory:
``` bash
cp ./kimfetch ~/
```

You may now unmount the iso file or disconnect the USB drive. 

# Step 5:
Navigate back to home directory:
``` bash
cd ~
```

Test the script:
``` bash
bash ./kimfetch
```
If the script executes as expected, you may go to Step 6. Otherwise, grant the script permission to execute:
``` bash
chmod +x ./kimfetch
```
Now try executing `kimfetch` again.

# Step 6:
We are going to edit an important script .bashrc, so make a back up for it just in case.
``` bash
cp ./.bashrc ./.bashrc-bak
```

Append the line `bash ./kimfetch` to the end of `.bashrc` file:
``` bash
sed -e '${s/$/\nbash\ .\/kimfetch/}' ./.bashrc >> ./.bashrc
```

# Clean up:
Test it out by either exiting and reopening the terminal, or enter the following command:
``` bash
clear; ./kimfetch
```
Due to the default size of the terminal, your fetch might look like this:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/10-prob.jpg)

To change the default size of the terminal, hover your cursor to either the left or right edge of the terminal window and drag it.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/10-2.jpg)

The option to save current size of terminal as default is shown below:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/10-3.jpg)

# Test It Out!
You should now have a lovely neofetch like output each time you open the terminal.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/10-final.jpg)

If you encounter any issue, post it [here](https://github.com/JiayuanWen/kimfetch/issues) and I will gladly help out.

[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)