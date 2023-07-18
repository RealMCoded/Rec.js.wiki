Installing Rec.js is easy, but requires you to run a few commands to get started.

# Part 1: Installing node.js

*If you already have node installed, go to [Step 2](#part-2-downloading-and-preparing-recjs-for-use)!*

node.js setup should be easy enough to do.

## Part 1.1: Download the node installer

You can find the node installer [here](https://nodejs.org/en/). I recommended that you use the LTS release of node as it tends to be more stable than the latest release.

## Part 1.2: Installation

When the installer is finished downloading, run the file. When it launches, you should see something like this.

![image](https://user-images.githubusercontent.com/34777184/213804951-d26375d0-31eb-4193-bcdd-e97a3acb043f.png)

Click "Next".

![image](https://user-images.githubusercontent.com/34777184/213805049-a20bba85-c888-4840-babc-c05137d65eb3.png)

Accept the terms and click "Next".

![image](https://user-images.githubusercontent.com/34777184/213805092-e00c6ea9-4fbe-4322-8cdd-293017227216.png)

If you want to install node to a different location, change it here. When you're done, click "Next".

![image](https://user-images.githubusercontent.com/34777184/213805162-fc4e48b4-a49a-4d4f-a246-f15cd4d31ccb.png)

I recommend you don't touch anything here and just click "Next".

![image](https://user-images.githubusercontent.com/34777184/213805235-475277b2-83af-4023-93d9-29eff78ca085.png)

None of the modules use this, so leave it unchecked and click "Next".

![image](https://user-images.githubusercontent.com/34777184/213805336-19f7ecd7-d7b7-4afe-9fd1-1ccf1e123f8c.png)

When you're ready, click "Install"!

If you get a UAC prompt, just allow it.

When the installer is done, click "Finish"!

![image](https://user-images.githubusercontent.com/34777184/213805456-4aabec87-4ff7-4b88-a4a7-6218220f7aa7.png)


# Part 2: Downloading and preparing Rec.js for use!

Now that you have node.js installed, you can now download Rec.js and get it ready for use!

## Part 2.1: Pick your version!

There are multiple versions of Rec.js you can choose from.

- [Latest Stable Release](https://realmcoded.github.io/Rec.js/download/stable.html) - The current stable release of Rec.js. The most stable offering. **Recommended** 
- [Latest Pre Release](https://realmcoded.github.io/Rec.js/download/pre.html) - The next version of Rec.js. Contains new features and is not as stable.
- [Latest Developer Release](https://github.com/RealMCoded/Rec.js/archive/refs/heads/master.zip) - Contains features that come out as soon as they are added. The least stable version with untested code. **Use at your own risk!**

If you have [`git`](https://git-scm.com/) installed, you can clone the project by running `git clone https://github.com/RealMCoded/Rec.js`.

*note: using git will download the Developer release*

## Part 2.2: Extract your download!

*If you used git, skip this step!*

Depending on what version you downloaded, your downloaded file will be called something different. No matter the case, the file will still have "Rec.js" in the name at the beginning.

Extract the folder that is in the ZIP file to a memorable location.

## Part 2.3: Install the requirements!

Now that you have the files for Rec.js on your computer, it's time to install the files that are required to make it work!

There are 2 ways to do this. With the install script that is included in the package or with typing the commands in the terminal. This part goes over the install process with a terminal.

To launch the terminal, you can either right click inside the directory where Rec.js is and click "Open in Terminal". It does not matter if your terminal is in PowerShell or Command Prompt mode.

With the terminal open, you can now run the command `npm i` to install all requirements.

If you get the error code `ENOENT`, you probably don't have the terminal open in the same location as Rec.js.

# Part 3: Running

To start the program, run the following command in the terminal: `npm run rec.js`. This will run the EZ-Menu which allows you to get quick access to the config utility and to start the server.

If you want to skip the EZ-Menu, there are ways to access the functions without it. Check out [Command Line Arguments](https://github.com/RealMCoded/Rec.js/wiki/Command-Line-Arguments) for more information.