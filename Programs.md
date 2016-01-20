You can leave out all settings except for the process name, obviously, Bowind will use default ones.
# <u>How To Enter</u>
Each line is for a single program. To enter options into the programs file put the option name, an equals sign, then the desired setting. To separate settings use a semicolon.
### Example
    d=15000;g=oldschool;n=JagexLauncher;p=C:\Path\To\JagexLauncher.exe;s=0,96,0,96
# <u>Aspect Ratio</u>
Aspect ratio is denoted by 'a'. Width and height are separated by a comma. This defaults to your main monitors aspect ratio.
### Example
    a=1366,768
# <u>Compatibility Mode</u>
Compatibility Mode is denoted by 'c'. This enables compatibility mode, if Bowind doesn't move windows try enabling this after double checking that you didn't typo the program name.
### Example
    c=true
# <u>Delay</u>
Delay is denoted by 'd'. This delays the resizing of windows, it is in milliseconds.
### Example
    d=1500
# <u>Arguments</u>
Arguments is denoted by 'g'. This lets you send arguments to the program. Only used if you're using Bowind to launch a program.
### Example
    g=oldschool
# <u>Name</u>
Name is denoted by 'n'. This is the name the process that you want to resize, leave off the .exe. You can find this by opening the program and looking in task manager.

![](https://a.pomf.cat/bbcnxz.png)
![](https://a.pomf.cat/pgimcj.png)

### Example
    n=DARKSOULS
# <u>Path</u>
Path is denoted by 'p'. This is the path to the program, only used if you're using Bowind to launch a program.
### Example
    p=C:\Program Files (x86)\Steam\steamapps\common\Starbound\win64\starbound_opengl.exe
# <u>Shift</u>
Shift is denoted by 's'. This shifts and resizes the window. It is read "move left,move up,increase width,increase height". This is only useful for a handful of games.
### Example
    s=0,96,0,96