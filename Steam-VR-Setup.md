## Using The PSMove SteamVR Driver 

After building, the win32\bin should be a complete binary distribution.  To use it:

1. If you haven't registered your OpenVR folder yet, run `src\openvr_plugin\InitialSetup.bat` and point it at your steam install folder (usually `C:\Program Files (x86)\Steam`).
2. Edit your config/steamvr.vrsettings to enable "activateMultipleDrivers".  This is what allows the psmove driver to co-exist with any HMD.  **Be sure to mind your commas.** Check vrserver.txt log to see if there were parse errors.  Many of the settings are described at https://developer.valvesoftware.com/wiki/SteamVR/steamvr.vrsettings .
```{
	...
	"steamvr" : {
        "activateMultipleDrivers" : true
   }
}```
3. Register the driver with the SteamVR runtime via the `src\openvr_plugin\ReinstallDriver.bat`.
4. If you are trying to use the psmove driver without an HMD, you might want to enable driver_null (no HMD) or set "requireHmd": false.
5. Launch the `PSMoveService.exe`

After starting SteamVR, you should see controllers blinking in the status window.  Inside the HMD you will see any active controllers and any ps3eye cameras.

You can use "vrcmd" (with no arguments) to see a list of devices to verify things are working.
use "vrcmd" to verify things are loading:

```...
Driver hydra : 2 displays
        Hydra (Serial number hydra0_controller0)
        Hydra (Serial number hydra0_controller1)
...
```

You can also use "vrcmd --pollposes" (followed by an index number to limit the output) to see things are working.