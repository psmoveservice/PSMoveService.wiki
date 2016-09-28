#Using The PSMove SteamVR Driver 

##Install SteamVR
It is under "Tools" in everyone's Steam Library. steam://install/250820

###Downloading pre-built PSMoveService Binaries
The easiest way to get started is to use a pre-built binaries from the [Releases](https://github.com/cboulay/PSMoveService/releases) page.

###Building PSMoveService from source
If you build the project from source in Win10 using the instructions from [[Building from source]], make sure you build the auto-generated "INSTALL" project in the PSMOVESERVICE.sln. This will generate a `win32/bin` folder with all of the binaries and scripts in it you need to get started.

##One Time Initial Setup
If you haven't registered your OpenVR folder yet, run `SteamVR_InitialSetup.bat` and point it at your steam install folder (usually `C:\Program Files (x86)\Steam\`). This generates a batch file that contains path to your SteamVR folder that the driver install and uninstall scripts use.

##Shutdown Everything
1. Close PSMoveService if it's running.
2. Close SteamVR if it's running.
3. Run process explorer and make sure there isn't a zombie vrserver.exe running

##Configure steamvr.vrsettings
1. Open `C:\Program Files (x86)\Steam\config\steamvr.vrsettings` 
2. Set "activateMultipleDrivers" to true.  This is what allows the psmove driver to co-exist with any HMD.
3. [Optional] If you are trying to use the psmove driver without an HMD, you might want to enable driver_null (no HMD) or set "requireHmd": false.
4. [Optional] Override the default button mappings .

The following ps move buttons are available:

  * "ps"
  * "move"
  * "select"
  * "start"
  * "trigger"
  * "triangle"
  * "circle"
  * "square"
  * "cross"

The following SteamVR buttons are available: 

  * "system"
  * "application_menu"
  * "grip"
  * "dpad_left"
  * "dpad_up"
  * "dpad_right"
  * "dpad_down"
  * "a"
  * "button_8"
  * "button_9"
  * ...
  * "button_30"
  * "button_31"
  * "touchpad"
  * "trigger"
  * "axis_2"
  * "axis_3"
  * "axis_4"

The button re-mappings need to be in their own "psmove" section. This is the default button mapping:

```
   "psmove" : {
      "ps" : "system",
      "move" : "touchpad",
      "trigger" : "trigger",
      "triangle" : "application_menu",
      "square" : "grip",
      "circle" : "a",
      "cross" : "button_8",
      "select" : "button_9",
      "start" : "button_10"
   },
```

In addition to the standard button remapping it is also possible to remap psmove buttons to 4 corners of the touch pad. This is useful for games that require some kind of directional touch pad interaction. 

```
   "psmove_touchpad_directions" : {
      "circle" : "touchpad_right",
      "cross" : "touchpad_left",
      "triangle" : "touchpad_up",
      "square" : "touchpad_down"
   }, 
```

If you want to have continuous motion over the touchpad, rather than just snapping to the four corners, you can map the motion of the controller to motion on the touchpad when the touch pad button is pressed. You need to have a psmove button mapped to the "touchpad" button (the "move" button is the most common one to use). Then you need to set the "use_spatial_offset_after_touchpad_press_as_touchpad_axis" flag to true (don't put true in quotes!). You can optionally set the "meters_per_touchpad_units" scale to set how much controller movement corresponds to how much touchpad movement:

```
   "psmove" : {
      "move" : "touchpad",
      "meters_per_touchpad_units" : 0.075,
      "use_spatial_offset_after_touchpad_press_as_touchpad_axis":true
   },
```

Finally it is possible to suppress controller rumble with the "rumble_suppressed" flag:

```
   "psmove" : {
      "rumble_suppressed" : true
   },
```

Here is what my steamvr.vrsettings file looks like. You don't need to mirror this, but just make sure the "activateMultipleDrivers" option and "psmove" section are in the right place. **Be sure to mind your commas. I strongly recommend pasting your settings file at [JSONLint.com](http://jsonlint.com/) to make sure you didn't mess up the formatting. I put this in bold because I just messed this up myself.** 

Check `vrserver.txt` log to see if there were parse errors.  Many of the settings are described at https://developer.valvesoftware.com/wiki/SteamVR/steamvr.vrsettings.

```   
{
   "camera" : {
      "enableCamera" : false,
      "enableCameraForCollisionBounds" : false,
      "enableCameraForRoomView" : false,
      "enableCameraInDashboard" : false
   },
   "collisionBounds" : {
      "CollisionBoundsStyle" : 4
   },
   "jsonid" : "vrsettings",
   "keyboard" : {
      "TutorialCompletions" : 1
   },
   "perfcheck" : {
      "heuristicActive" : true
   },
   "steamvr" : {
      "activateMultipleDrivers" : true,
      "allowReprojection" : true,
      "directMode" : true,
      "directModeEdidPid" : 43521,
      "directModeEdidVid" : 53794
   },
   "version" : "1",
   "psmove" : {
      "ps" : "system",
      "move" : "touchpad",
      "trigger" : "trigger",
      "triangle" : "application_menu",
      "square" : "grip",
      "circle" : "a",
      "cross" : "button_8",
      "select" : "button_9",
      "start" : "button_10",
      "rumble_suppressed" : false,
      "use_spatial_offset_after_touchpad_press_as_touchpad_axis":true
   }
}
```

##Installing the PSMove SteamVR drivers
1. Register the driver with the SteamVR runtime via the `SteamVR_ReinstallDriver.bat`.
2. Launch the `PSMoveService.exe`
3. Launch SteamVR. 

You should see a new green base station icon for every PS EYE tracker you have connected and a green controller icon for every PS Move controller connected. When you put on your HMD and are in the SteamVR lobby you should see tracker and controller models close to where they are in the real world.

You can use "vrcmd" (with no arguments) to see a list of devices to verify things are working.
use "vrcmd" to verify things are loading. You should see entries for PSMove controllers.

You can also use "vrcmd --pollposes" (followed by an index number to limit the output) to see things are working.

##Uninstalling the PSMove SteamVR drivers
1. Stop SteamVR
2. Run `SteamVR_UninstallDriver.bat`
3. Run SteamVR. The additional base station and controller icons in the SteamVR status window should now be gone.