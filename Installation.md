# Script host
First thing required is a component which will host the script files (in JS language) provided by this repository; this component adds new UI panels which may be added to any layout to load such scripts. In resume, these are the following steps:
1. Download and install a compatible script [host component](./Installation#spider-monkey-panel-smp--jsplitter-installation).
2. Add a script host panel to your [UI layout](./Installation#smp--jsplitter-ui-layout-and-panel-configuration).
3. Download and install the script files (as [package](./Installation#as-package-recommended) or [file](./Installation#as-script-file-not-recommended)). 
4. Add buttons to [toolbar](./Toolbar-Configuration).

## Spider Monkey Panel (SMP) / JSplitter installation
**[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/) 1.6.1+** or **[JSplitter](https://foobar2000.ru/forum/viewtopic.php?t=6378) 3.6.1.0+ is required.** Scripts are compatible with both components and both may be installed at the same time; check this [page for more info](./SMP-vs-JSplitter-notes).

For SMP and foobar v1.6+, It's recommended to download this [v1 mod](https://github.com/regorxxx/foobar2000-assets/raw/main/Spider%20Monkey%20Panel/foo_spider_monkey_panel-v1.6.1-mod.fb2k-component) which includes some improvements (see [here](https://github.com/regorxxx/foobar2000-assets/tree/main/Spider%20Monkey%20Panel)). If you are on foobar2000 v2+ then use this [v2 mod](https://github.com/marc2k3/foo_spider_monkey_panel) instead.

Add the component to your foofar2000 installation at the Preferences\Components section. Then click install and load the component file.

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/5406892f-4927-4eee-a466-a42622a79dce)

## SMP / JSplitter UI layout and panel configuration
An SMP or JSplitter panel must be added to the current layout anywhere on the UI. There are some minor differences between the Default UI (DUI) and Columns UI (CUI), but in both cases the layout can be edited using the menu ’View\Layout\Live editing’:

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/c0e63f70-547a-4d34-9bcb-6f936afa39bc)

Multiple SMP or JSplitter panels can be added to a layout (being totally independent entities), therefore multiple script panels may be added. 

After a panel has been added to the current UI, it must be configured to load the main script file (**different for every script/package**), either as package or file (**as required on the next steps below**). It can be done by right clicking on the blank SMP/JSplitter panel.

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/dd62b2a5-1cb1-40ee-be8c-bd921e12ac6a)

**Set an unique name for the panel so popups can use it instead of panel UUIDs.**

# Scripts files and dependencies
## As package (recommended)
Download the package zip file at the releases page, and import the file 'as is' using the 'Package manager' at the Spider Monkey Panel/JSplitter Configuration window. The 'Package manager' can be found at the panel menu (**Shift + Win + R. Click anywhere on the panel**), at 'Configure panel...'.

![image](https://github.com/user-attachments/assets/4026258e-d456-40de-94d1-9187b94cdeac)![image](https://github.com/user-attachments/assets/6634296c-f36d-41c8-839e-c3d8e6909fb3)

Click on 'Import' and load the package zip file previously downloaded. Then select it at the list (as shown on the right window).

![image](https://user-images.githubusercontent.com/83307074/236961773-89e1ac08-f06b-486d-bb84-f9226896d60d.png)

Close all these SMP/JSplitter windows and follow the instructions at the UI. After that you can directly add buttons to the toolbar as explained **[here](./Toolbar-Configuration)**.

## As script file (not recommended)
Copy all files from the zip into a folder within foobar profile path. For ex: '[profile]\xxx-scripts\'. 

* For standard installations: `C:\Users\yourUser\AppData\Roaming\foobar2000\xxx-scripts\...`
* For portable installations >= 1.6: `.\foobar2000\profile\xxx-scripts\...`

If there is no such path, create the required folder and copy the files there. 

Multiple scripts may share some files (specially helpers) so overwrite if asked to do so. Then load the script named ’**infinity_tools.js**’ into a [SMP/JSplitter panel within foobar (as shown above)](./Installation#smp--jsplitter-ui-layout-and-panel-configuration). After that you can directly add buttons to the toolbar as explained **[here](./Toolbar-Configuration)**.

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/dd62b2a5-1cb1-40ee-be8c-bd921e12ac6a)

## Dependencies
**Some tools may require additional components**, but they are **optional**:
- [Playback Statistics](https://www.foobar2000.org/components/view/foo_playcount): Component required to retrieve playback statistics.
- [Enhanced Playback Statistics](https://www.foobar2000.org/components/view/foo_enhanced_playcount): Component required to retrieve playback statistics.

**There are also optional binaries dependencies, check this [section](./Binaries-usage)**

**Additionally, some fonts are required on the system**: Font Awesome (v4.7.0+), Arial Unicode MS, Segoe UI and Tahoma.

They can be found [here](https://github.com/regorxxx/foobar2000-assets/tree/main/Fonts). Install them by double clicking on the ’.ttf’ files and then selecting the ’install’ option (requires Admin rights).

If any font is missing, warnings will be shown with popups and instructions to fix it.

# Portable installations tip
When the script finds it’s being loaded within a portable installation, it will set the default paths using relative paths. It will also warn with popups and/or the console about the -non recommended use of absolute paths on portable installations.

## Note on upgraded portable installations
If you upgraded to >1.6 from an older portable version then it may be possible that the ’profile’ folder does not exist. In such case you have to create it and move all the configuration folders/files to it (ask for support at the forum in this case).

# Multiple panels
Multiple panels are allowed without any special requisite. Note all panels will use by default the same cache (to speedup their processing). Some features may require every panel to have different names, it will be warned via popups.

# Updating from older script versions
There is nothing special to do but following the standard installation steps and overwriting all files as needed. In case an update changes something or requires an additional step, that will be warned on the release itself.