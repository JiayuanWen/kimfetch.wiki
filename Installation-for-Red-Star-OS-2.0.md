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
### Step 3a (VM):
An icon should show up on your VM desktop. Red Star OS should also prompt you with what to do with the mounted iso. If no prompt, simply double-click the icon. 

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/4a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/5-1.jpg)

### Step 3b (PC):
A drive icon should show up on your desktop, double click it to open it.

# Step 4:
Copy, then paste the kimfetch file to your home directory.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/5-2.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/5-3.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/5-4.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/5-5.jpg)

After that, you may unmount the iso or unplug your USB. 

# Step 5:
Open up the terminal. The location is shown in screenshot:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-2.jpg)

You may drag the icon to the bottom menu bar to create a shortcut.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/6-extra.jpg)

# Step 6:
Test the script by typing the following command:
``` bash
bash ./kimfetch
```
If the script executes as expected, you may go to Step 8. Otherwise, grant the script permission with the following command:
``` bash
chmod +x ./kimfetch
```
Now try the previous command again.

# Step 7:
Enter the following command to copy the `.bashrc` to `bashrc` so that it is visible:
``` bash
cp ./.bashrc ./bashrc && chmod +wx ./bashrc
```
A file named bashrc should be visible in your home directory.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/8-1.jpg)

# Step 8:
Double click on the bashrc file, a text editor should show up. 

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/9-1.jpg)

Append the following to the end of the file:
``` bash
bash ./kimfetch
```
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/9-2.jpg)

Save the file

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/9-3.jpg)

# Step 9:
Now close the editor. Back to your terminal, copy `bashrc` back to `.bashrc` by typing:
``` bash
cp ./bashrc ./.bashrc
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

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2/10-4.jpg)

If you encounter any issue, post it [here](https://github.com/JiayuanWen/kimfetch/issues) and I will gladly help out.

[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)