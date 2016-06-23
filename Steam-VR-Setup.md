#Using The PSMove SteamVR Driver 

##Install SteamVR
It is under "Tools" in everyone's Steam Library. steam://install/250820

##Downloading pre-built PSMoveService Binaries
The easiest way to get started is to use a pre-built binaries from the [Releases](https://github.com/cboulay/PSMoveService/releases) page.

##Building PSMoveService from source
If you build the project from source in Win10 using the instructions from [[Building from source]], make sure you build the auto-generated "INSTALL" project in the PSMOVESERVICE.sln. This will generate a `win32/bin` folder with all of the binaries and scripts in it you need to get started.

##One Time Initial Setup
If you haven't registered your OpenVR folder yet, run `SteamVR_InitialSetup.bat` and point it at your steam install folder (usually `C:\Program Files (x86)\Steam\`). This generates a batch file that contains path to your SteamVR folder that the driver install and uninstall scripts use.

##Installing the PSMove SteamVR drivers
1. Close SteamVR if it's running.
2. Edit your `C:\Program Files (x86)\Steam\config\steamvr.vrsettings` to enable "activateMultipleDrivers".  This is what allows the psmove driver to co-exist with any HMD.  **Be sure to mind your commas.** Check vrserver.txt log to see if there were parse errors.  Many of the settings are described at https://developer.valvesoftware.com/wiki/SteamVR/steamvr.vrsettings.

Here is what my steamvr.vrsettings file looks like. You don't need to mirror this, but just make sure the "activateMultipleDrivers" option is in the right place.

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
   "version" : "1"
}
```
3. If you are trying to use the psmove driver without an HMD, you might want to enable driver_null (no HMD) or set "requireHmd": false.
4. Register the driver with the SteamVR runtime via the `SteamVR_ReinstallDriver.bat`.
5. Launch the `PSMoveService.exe`
6. Launch SteamVR. 

You should see a new green base station icon for every PS EYE tracker you have connected and a green controller icon for every PS Move controller connected. When you put on your HMD and are in the SteamVR lobby you should see tracker and controller models close to where they are in the real world.

You can use "vrcmd" (with no arguments) to see a list of devices to verify things are working.
use "vrcmd" to verify things are loading. You should see entries for PSMove controllers.

You can also use "vrcmd --pollposes" (followed by an index number to limit the output) to see things are working.

##Uninstalling the PSMove SteamVR drivers
1. Stop SteamVR
2. Run `SteamVR_UninstallDriver.bat`
3. Run SteamVR. The additional base station and controller icons in the SteamVR status window should now be gone.