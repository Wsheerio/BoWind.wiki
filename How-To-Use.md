# <u>Basic Use</u>
For most games you can get away with the configuration containing just the process name.
### Example
In this example I'll be resizing Fallout 4.

    n=Fallout4
After setting the program configuration I simply open Fallout 4 then open BoWind. With debug set to true BoWind will stay open after resizing and display information on what it has done, each time enter is pressed it will resize again. With debug set to false BoWind will close after resizing.
# <u>Shortcuts</u>
BoWind can launch programs, this is useful as you can make a shortcut and it will launch the program and resize it all in one action.
### Example
Again, I'll be resizing Fallout 4 in this example.

    d=2500;n=Fallout4;p=C:\Path\To\Fallout4.exe
In this case I want to delay BoWind from resizing Fallout 4 because the game takes a few seconds to launch, I use the delay setting to delay the rezising by 2500ms. I include the path to the executable so that BoWind knows what to launch.

After setting the program configuration I need to create a shortcut to BoWind that tells it that I want to launch Fallout 4. To do this I simply right click BoWind.exe, press create shortcut, and add the process name, "Fallout4", into the target text box in the properties window of the shortcut. Don't forget the space and quotations.

![](https://a.pomf.cat/tifive.png)
![](https://a.pomf.cat/smzvbb.png)
![](https://a.pomf.cat/ykqwan.png)

Now simply opening the shortcut will launch Fallout 4 and resize it. BoWind will always close regardless of your debug setting if it is used to launch a program.

# <u>Shortcut Override</u>
Shortcuts support overriding program settings. These are entered in the same way that settings are entered into programs.txt. These settings are entered in the target text box in the properties window of the shortcut after the process name.

### Example
In this example I'll be creating shortcuts to launch Runescape and Oldschool Runescape.

    d=15000;g=oldschool;n=JagexLauncher;p=C:\Path\To\JagexLauncher.exe;s=0,96,0,96
In this case I want to delay BoWind from resizing Oldschool Runescape because the game takes quite a while to launch, I use the delay setting to delay the rezising by 15000ms. I use an argument here because both Runescape and Oldschool Runescape are launched from the same program, passing it the "oldschool" argument tells it to launch Oldschool Runescape. I include the path to the executable so that BoWind knows what to launch. I shift the window up 96 pixels and increase the height by 96 pixels to hide the ad at the top of the client.

After setting the program configuration I create a shortcut in the same way that I did with Fallout 4 and then I'm done.

Here comes the usefulness of setting overrides. I already have a configuration for JagexLauncher so if I want to launch Runescape from BoWind I need to override the argument.

Using the same program configuration and creating a shortcut in the same way that I did previously I add the argument "g=runescape;d=4000" into the target text box of the properties window of the shortcut. This tells it to replace the argument set in the program configuration with "runescape" and to replace the delay in the program configuration with "4000". Don't forget the space and quotations.

![](https://a.pomf.cat/ewnbjo.png)


After this I open the newly created shortcut and instead of launching Oldschool Runescape it launches Runescape.