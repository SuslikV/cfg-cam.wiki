# First run of the application #

1. Download application's file with the `.exe` extension - https://github.com/SuslikV/cfg-cam/releases (or unpack the `.7z` archive with the [7-zip](https://www.7-zip.org/) archiver)
2. Place `WebCameraConfig.exe` file to any new empty folder you have access to. For example make the: `C:\My programs\WebCameraConfig` folder.

Now you can use cmd line to enter commands manually, but better to prepare few `.cmd` files to run them by double-click or just <kbd>Enter</kbd> button any time later.



### Prepare command files ###

Here we going to prepare few command files:

3. Open _Notepad_ application of Windows (or use [notepad++](https://notepad-plus-plus.org/), its minimalist version is enough for your needs) and write next command to it:

`"C:\My programs\WebCameraConfig\WebCameraConfig.exe" --savedev`

where the path in double quotes `""` is path to the cfg-cam application from p.2. and `--savedev` is actually the command.

4. Choose file menu option _Save as..._ of the editor to save this newly created command file. In the folders tree of the save file dialog select the folder where you placed the `WebCameraConfig.exe` file from p.2 (the file will be shown on the list). In the _File name_ field type:

`save all devices settings.cmd`

overwrite any `.txt` extensions - you need to save `.cmd` file. And click _Save_ button to save the changes.
Now you have two files:

    save all devices settings.cmd
    WebCameraConfig.exe

at the same folder.



### Saving web-camera device settings ###

5. Connect USB web-camera device to the PC and run any application (Skype setting, OBS Studio video device properties etc.) that will show the camera image on the screen (camera's led will lights on).

6. In file explorer of Windows double-click (or just hit <kbd>Enter</kbd> button) over the `save all devices settings.cmd` file from the p.4.

The application will run in a small black window that immediately closes. New file named `cam_sett.cfg` will appear under the same folder:

    cam_sett.cfg
    save all devices settings.cmd
    WebCameraConfig.exe

All device current settings (that are supported by the cfg-cam) were saved.



### Apply saved settings ###

To apply settings saved in p.6:

7. Connect USB web-camera device to the PC and run any application (Skype setting, OBS Studio video device properties etc.) that will show the camera image on the screen (camera's led will lights on).

8. In file explorer of Windows double-click (or just hit <kbd>Enter</kbd> button) over the `WebCameraConfig.exe` file that lies at the same folder as `cam_sett.cfg` from p.6.

The application will run in a small black window that immediately closes. All device saved settings were applied.



### More info ###

See [Advanced Usage](https://github.com/SuslikV/cfg-cam/wiki/Usage-(Advanced))