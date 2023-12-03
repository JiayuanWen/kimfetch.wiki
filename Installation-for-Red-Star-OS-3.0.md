[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)

# Before Continuing
* Red Star OS 3.0 has built-in anti-tamper measures, any modification to the system will result in boot-loop, system freeze, or file-system corruption. To disable these measures, we will be using [RedStar Tools](https://github.com/takeshixx/redstar-tools) for Step 4-7.
* Some steps diverge into two. You only have to follow one base on your scenario.
  * Steps labeled "a" denote steps to follow if your OS is installed on a Virtual Machine (VM).
  * Steps labeled "b" denote steps to follow if your OS is installed on a physical machine (PC). 
* If you installed Red Star OS on a PC, you need a second PC and a USB flash drive to do the work; If you installed Red Star OS on a VM, do the work on your host system.

# Step 1:
### Step 1a (VM):
Download the script iso and RedStar Tools iso from [here](https://github.com/JiayuanWen/kimfetch/releases/latest) and save them somewhere convenient.

### Step 1b (PC):
Plug in your USB drive, download the script file and RedStar Tools archive from [here](https://github.com/JiayuanWen/kimfetch/releases/latest) and save them to your USB drive.

# Step 2:
### Step 2a (VM):
Skip to Step 3a.

### Step 2b (PC):
Since the archives are in .7z format, you need [7-Zip](https://7-zip.org/) to extract the files.

# Step 3:
### Step 3a (VM):
Boot up your Red Star OS, login, then detach control from your VM (VirtualBox is Left Ctrl, VMware is Ctrl + Alt). Mount redstar-tools.iso to your VM. Screenshots below shows how to do it for VirtualBox 7.0.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/3a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/3a-2.jpg)

### Step 3b (PC):
Boot up your Red Star and login. Then, plug in your USB drive.

# Step 4:
Open up the terminal, the location is shown below:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/4a-1.gif)

You can create a shortcut by dragging it onto the dock:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/4a-extra.gif)

### Step 4a (VM):
Navigate into the iso with the following command:
``` bash
cd /media/redstar-tools/
```

### Step 4b (PC):
Navigate into your USB with the following command:
``` bash
cd /media/<your-usb-name>
```
If nothing shows up, try `/mnt`
``` bash
cd /mnt/<your-usb-name>
```

# Step 5:
On your terminal, unlock root with `rootsetting`:

For the first prompt, type in your system password. For the second prompt, create your desired root password (top is set password, bottom is confirmation).

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/5-1.gif) \
<sub><sub>Credit: [Mental Outlaw](https://www.youtube.com/@MentalOutlaw)</sub></sub>

Afterward, enter superuser mode with `su` command, type in the root password you created when asked. Your command prompt should change from `$` to `#`

# Step 6:
Create a folder for RedStar Tools at root's home directory
``` bash
mkdir ~/redstar-tools
```

Copy the contents in the iso (or usb ) over
``` bash
cp -r ./* ~/redstar-tools/
```

Now go to the `redstar-tools` directory:
``` bash
cd ~/redstar-tools
```

# Step 7:
Give `defuse.sh` permission to execute, then execute the script:
``` bash
chmod u+x ./defuse.sh; ./defuse.sh
```
Restart the system as instructed by script. \
Alternatively, you can follow instructions provided [here](https://github.com/takeshixx/redstar-tools) to defuse Red Star OS manually. 

You may now choose to keep or remove RedStar Tools. To remove:
``` bash
cd ..
rm -rf ./redstar-tools
```

Back to normal user mode by typing `exit`, the prompt should change from `#` back to `$`.

You may now unmount your RedStar Tools iso. If you're installing via USB drive, keep it plugged in.

# Step 8:
### Step 8a (VM):
Now, mount your kimfetch iso:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/3a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/8a-1.jpg)

### Step 8b (PC):
You may skip to Step 9.

# Step 9:
### Step 9a (VM):
On your terminal, go into your kimfetch iso:
``` bash
cd /media/kimfetch/
```

Copy the kimfetch script to home directory:
``` bash
cp ./kimfetch ~/
```

### Step 9b (PC):
Check if you are still on your USB drive with `ls`. If not, refer back to Step 4b:
``` bash
cd /media/<your-usb-name> # Or 'cd /mnt/<your-usb-name>' if your USB is mounted to /mnt instead.
```

Copy the kimfetch script to home directory:
``` bash
cp ./kimfetch ~/
```

Now, navigate to home directory yourself:
``` bash
cd ~
```

# Step 10:
Give `kimfetch` permission to execute:
``` bash
chmod +x ./kimfetch
```

Test it out by running:
``` bash
./kimfetch
```

# Step 11:
We are going to edit an important script `.bashrc`, so make a back up for it just in case.
``` bash
cp ./.bashrc ./.bashrc-bak
```

Append the line `bash ./kimfetch` to the end of `.bashrc`
``` bash
sed -e '${s/$/\nbash\ .\/kimfetch/}' ./.bashrc >> ./.bashrc
```

# Clean up:
Test it out by either exiting and reopening the terminal, or enter the following command:
``` bash
clear; ./kimfetch
```

The fetch output might look odd initially due to the default size of the terminal window.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/c-1.jpg)

Change the window by dragging the bottom right corner:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/c-2.jpg)

The button to save current size is located here:

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3/c-3.jpg)

# Test It Out!
You should now have a lovely neofetch like output every time you open up the script.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/screenshot-2.png)

If you encounter any issue, post it [here](https://github.com/JiayuanWen/kimfetch/issues) and I will gladly help out.

[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)