[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)

### Note:
If you installed Red Star OS on a physical PC, you need a second PC to do the work. If you installed Red Star OS on a virtual machine, do the work on your host system.

# Step 1:
Download the script archive from [here](https://github.com/JiayuanWen/kimfetch/releases/latest) and save it somewhere convenient.
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/1-1.JPG)

# Step 2:
Since the archive is in .7z format, you need [7-Zip](https://7-zip.org/) to extract the two files.
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/2-1.jpg)

# Step 3:
### Step 3a (Virtual Machine):
Boot up your Red Star OS, login, then detach control from your VM (VirtualBox is Left Ctrl, VMware is Ctrl + Alt). Mount kimfetch.iso to your VM. Screenshots below shows how to do it for VirtualBox 7.0.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/3a-2.jpg)

### Step 3b (Physical PC):
Coming soon...

# Step 4:
### Step 4a (Virtual Machine):
An icon should show up on your VM desktop. Red Star OS should also prompt you with what to do with the mounted iso. If no prompt, simply double-click the icon. 

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/4a-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/5-1.jpg)

### Step 4b (Physical PC):
Coming soon...

# Step 5:
Copy, then paste the kimfetch file to your home directory.

![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/5-2.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/5-3.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/5-4.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/5-5.jpg)

# Step 6:
Open up the terminal. Shortcut location is shown in screenshot:
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/6-1.jpg)
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/6-2.jpg)

# Step 7:
Test the script by typing the following command:
```
bash ./kimfetch
```
If the script executes as expected, you may go to Step 8. Otherwise, grant the script permission with the following command:
```
chmod +x ./kimfetch
```
Now try the previous command again.

# Step 8:
Enter the following command to copy the `.bashrc` to `bashrc` so that it is visible:
```
cp ./.bashrc ./bashrc && chmod +wx ./bashrc
```
A file named bashrc should be visible in your home directory.
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/8-1.jpg)

# Step 9:
Double click on the bashrc file, a text editor should show up. 
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/9-1.jpg)

Type in the following at the end of the file:
```
bash ./kimfetch
```
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/9-2.jpg)

Save the file
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/9-3.jpg)

You may now dismount the iso.

# Test It Out!
Now close the editor. Back to your terminal, type in `exit` to close it. Then follow Step 6 to open the terminal.
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/6-1.jpg)

You should now have a lovely neofetch like output each time you open the terminal.
![](https://github.com/JiayuanWen/kimfetch/blob/main/screenshots/tutorial/10-1.jpg)

If you encounter any issue, post it [here](https://github.com/JiayuanWen/kimfetch/issues) and I will gladly help out.

[<- Back to homepage](https://github.com/JiayuanWen/kimfetch/wiki)