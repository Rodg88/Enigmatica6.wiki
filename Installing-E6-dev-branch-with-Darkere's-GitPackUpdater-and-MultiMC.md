To update an existing instance, just download GitPackUpdater https://github.com/Darkere/GitPackUpdater/releases/ and see the section below on using it. To install the dev branch of E6 in a new instance, and allow for quick and easy updates, first use your modpack manager of choice. I recommend MultiMC, and will reference it in the guide, but curseforge/GD etc should work the same. And if you don't have it, you'll also need to install git: https://git-scm.com/downloads

First in MultiMC, create a new instance, with MC 1.16.5 and latest forge.

![](https://i.imgur.com/wO6Y2yq.png)

Run the instance once to download forge etc, and then open the instance folder (the folder that contains the mods/config folders). It should look something like this:

![](https://i.imgur.com/yRlrc64.png)


Then download Darkere's pack installer/updater, by downloading the zip file under 'assets' here: https://github.com/Darkere/GitPackUpdater/releases/

Open the zip file, and copy these two files into the instance folder:

![](https://i.imgur.com/0ENcKlP.png)


The instance folder should look like this:

![](https://i.imgur.com/UhR2NTT.png)


Then open `Run UpdateInstall.bat`. If you get a security alert from windows, press the underlined `More info`, then you can choose `Run anyway`

![](https://i.imgur.com/8gydsrE.png)


You'll get a window showing the progress of downloading the instance:

![](https://i.imgur.com/YF0xeKX.png)


And now you're done! You can check your mods folder, should be full of mods:

![](https://i.imgur.com/TSS4zch.png)


After setup is done, it will show you what forge version the pack was actually built against, so you can update your instance to match if you have any issues (see 'current commit' in red):

![](https://i.imgur.com/tVnqRmK.png)


You can now update the pack to the the latest dev version by running `Run UpdateInstall.bat` again.

I also highly recommend using Niller's JVM arguments (pinned in the Enigmatica discord server in #performance), and setting 6-7Gigs of RAM, you can set them in the Settings tab of Edit Instance window in MultiMC: 

![](https://i.imgur.com/pD5f5Cj.png)