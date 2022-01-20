To install the dev branch of E6 and allow for quick and easy updates, first install Github Desktop and MultiMC.
Then in MultiMC, create a new instance, with MC 1.16.5, and the forge version found near the top of this file (36.2.22 in this case):
https://github.com/EnigmaticaModpacks/Enigmatica6/blob/develop/minecraftinstance.json
![](https://i.imgur.com/wO6Y2yq.png)
![](https://i.imgur.com/ASqtNIg.png)

Give it a test launch:
![](https://i.imgur.com/5oCmtIg.png)

Then open the minecraft folder, and take note of the file path:
![](https://i.imgur.com/yRlrc64.png)

Then delete everything in there so it's empty. Github won't clone the instance into a folder that already has files in it.

Now go to Github Desktop, and in the File menu choose 'Clone Repository'. Then pick the URL tab and put in the Enigmatica 6 repo URL in there `https://github.com/EnigmaticaModpacks/Enigmatica6`, and fill in the local path to be exactly the path to the minecraft folder you emptied previously (delete the last "Enigmatica 6" from the path:
![](https://i.imgur.com/eYIFsQT.png)

Then under 'current branch' pick origin/develop, and press fetch origin:
![](https://i.imgur.com/4ES6ZRT.png)

Your minecraft instance folder should look something like this now, with the .github folder etc:
![](https://i.imgur.com/DrSQquc.png)

Now you need to replace the files you deleted from the instance folder before you installed the github files, in the 'edit instance' window in MultiMC, in the version tab you can press 'download all' and/or reload (i pressed both to be sure):
![](https://i.imgur.com/061fxSj.png)

Then back in the instance folder, go into the automation folder, and (on windows) run `InstanceSyncSetup.bat` (linux/mac use the .sh version)
![](https://i.imgur.com/0zLVnXl.png)

It should look like this:
![](https://i.imgur.com/oAAmVbL.png)

You should now be good to go! Launch the instance:
![](https://i.imgur.com/LVDrFrW.png)

Now to update, all you need to do is press 'fetch origin' and if there's an update, press it again to 'pull origin'. Doing this form now in will auto-run InstanceSyncSetup too, so you shouldn't need to worry about mod updates ether.
![](https://i.imgur.com/eJW69Am.png)

I also highly recommend using Niller's JVM arguments (pinned in the Enigmatica discord server in #performance), you can set them in the Settings tab of Edit Instance window in MultiMC:
![](https://i.imgur.com/pD5f5Cj.png)
You will also probably want about 6GB of ram assigned.

On the left in Github Desktop is the changes on your machine from default dev branch, once you run `/mode expert` in game, some more files will show up here, but that's normal.