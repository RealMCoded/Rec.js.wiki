> ## ⚠️ *This tutorial is unfinished.*

> ## ⚠️ *THIS IS AGAINST THE REC ROOM TERMS OF SERVICE - FOR EDUCATIONAL USE ONLY!*

**This guide only works for builds up to December 2018. Any builds made after then will not work with this method.**

# Gathering Tools

For this guide, you will need:

- A Hex Editor ([HxD](https://mh-nexus.de/en/hxd/)) (for changing the photon servers)

- C# Decompiler ([dnSpy](https://github.com/dnSpy/dnSpy/releases/tag/v6.1.8)) (for changing the recnet api)

- A Photon PUN Server ([You can get one here for free for 25 CCUs](https://www.photonengine.com/pun))

- A Photon Voice Server ([You can get one here for free for 25 CCUs](https://www.photonengine.com/voice))

- A Build of your choice ([Wiki: How to download builds](https://github.com/RealMCoded/Rec.js/wiki/How-to-download-builds))

*note: these are the tools I recommend, but you may exchange one for another that does the same job.*

This is not a guide on how to install these tools

# How to edit the Photon Servers

**For now, read [this reply for a partial tutorial](https://github.com/RealMCoded/Rec.js/discussions/6#discussioncomment-6346196)**

# How to edit the RecNet Servers

For this tutorial, please download A C# Decompiler like [dnSpy](https://github.com/dnSpy/dnSpy/releases/tag/v6.1.8).

## Step 1: Loading the Rec Room Assembly DLL

After extracting the contents of the ZIP you downloaded and launching the `dnspy.exe` file, you should see a window that looks somewhat like this. If there are files in the side bar, just ignore them.

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/4f808ef5-6161-4a77-9e13-66621d66baf2)

Now, to load the `Assembly-CSharp` file, Go to the directory where your build of Rec Room is that you want to modify, Go into the `Recroom_Release_data` folder, and then locate the folder called `Managed`. When you open that folder you should see a file called `Assembly-CSharp.dll` at the top.

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/cf72a109-bf5f-410f-bdab-2d691e353f2e)

Drag and drop that file into dnSpy's Assembly Explorer tab.

If you window looks like this, you have completed Step 1!

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/b5ea6fa9-dffb-4f88-a4ff-de5db86e7c7d)

## Step 2: Modifying the server

Click on the `Assembly-CSharp (0.0.0.0)` file, and then on the purple `Assembly-CSharp.dll` that appears after that. The Asset Explorer should look like this.

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/d759437e-385d-424c-a808-6bafc9368404)

> *note: some things might be different depending on your version, all that matters is that there is a yellow item called `RecNet`*.

### 🛑 STOP!

Depending on what build you have, it may take a little more effort in order to modify the Rec Net API.

- 2016 / Early 2017 build? Click Here!

- March 2017 and onwards? Click Here!

### For 2016 / Early 2017 builds (Jan, Feb.)

Click on the yellow `RecNet` item and look for a green item called `Core`.

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/a7317a8c-1c7f-48fd-8530-2ab0dde5863e)

After clicking it, your window should look like this...

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/0b60f81c-06b6-4cdc-9f2f-5f3b407743a1)

Click into the big box with all of the code in it and press `CTRL` + `F`. You should see a box that appears like this in the top right,

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/5d874270-7fe1-4a6f-b6a2-c5c9a668874e)

For your first item, search for the term "REC_NET_HTTP_URL". Look for an item that looks like this...

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/2a4d3425-db02-4c6d-890d-ab40e823cf79)

> *note: the part that says "http://localhost:2016" will be different for you*

Right click on the brown text and click "Edit IL Instructions..."

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/72006e1f-a8c6-46a9-a20d-91f61067b35e)

After clicking that, you should see a window that looks like this...

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/674a28e7-4d92-4acd-a820-0188dbfe623a)

Replace `https://recroom.againstgrav.com/` with `http://localhost:2016/` for 2016 builds, `http://localhost:2017/` for 2017 builds, or `http://localhost:2018/` for 2018 builds.

Replace `wss://recroom.againstgrav.com/` with `ws://localhost:20161/`.

## > This part of the tutorial ends here. Click [here]() to skip to how to save.

### March 2017 onwards (until December 2018)

Click on the yellow `RecNet` item and...

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/fac0e942-bec5-41a5-b796-431042c9a6da)

Yikes! That's obfuscation!

> *To be completed sometime in the future...*

## Step 3: Saving your DLL

At the top of the window, Click File, and then click Save Module

![image](https://github.com/RealMCoded/Rec.js/assets/34777184/35111ae6-9d3a-4230-b1af-e271edc30557)

Click OK on the window that appears and wait for it to finish saving the file. After that you can close dnSpy and launch the server and game!
