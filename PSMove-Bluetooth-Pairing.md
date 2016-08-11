#Overview
Before you can receive data from the PS Move, it must be paired to a bluetooth radio. Every bluetooth radio has a MAC address of the form: "xx:xx:xx:xx:xx:xx". Both the bluetooth adapter and the PS Move controller have their own unique MAC addresses. Pairing the controller means registering the MAC address of bluetooth adapter in the PS Move controller, which is done when the PS Move Controller is connected to a PC via USB. The PSMoveConfig tool is used to walk you through the pairing process.

#Install Bluetooth Adapter
First, make sure you have a bluetooth adapter installed on your PC. I've typically used the ASUS-BT400, but that specific adapter isn't a requirement, I've just had good luck with it.

1. Plug in the ASUS-BT400
2. Let Windows recognize it
3. Install the bluetooth driver that comes on the CD (On Win10 the native drivers that get auto-installed appear to be all you need).
4. There should be a bluetooth icon that shows up on your task tray

#Pairing a Controller
1. Make sure PSMoveService is running if it isn't already (can confirm by going to the Task Manager)
2. Launch the PSMoveConfigTool
3. Open the "Controller Settings" menu. You should see an empty list and the MAC address of your bluetooth adapter. 

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ControllerPairing/EmptyControllerList.jpg)
4. Plugin the PSMove controller you want to pair. The menu should refresh and present you with an option to "Pair USB controller". 

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ControllerPairing/PairController.jpg)
5. Once pairing begins, you should see a progress bar appear. Disconnect the controller from USB and press the small PS button in the middle of the controller. You should see the small red LED on the bottom of the controller start to flash. Hopefully the progress bar will also start increasing at this point. If the red LED stops flashing, just press the small PS button again. Progress may jump backwards a few times as the bluetooth pairing may need to restart. You can thank the Windows Bluetooth stack for this janky pairing experience.

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ControllerPairing/PairingProgress.jpg)
6. If pairing completed successfully, the small red LED should now be solid and you'll be back at the controller list with a list of details about the controller.

**IMPORTANT NOTE:** Every time you return to this controller list screen it will revert to controller 0. If you are using multiple Move controllers then you need to click the right arrow to move to the relevant controller before continuing. You need to do this every single time you are on this screen!

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ControllerPairing/PairedControllerList.jpg)
7. You only ever have to pair a controller to a bluetooth adapter once (ever). If you unplug the bluetooth adapter or restart your machine the PS Move will disconnect and the red LED will turn off. Simply press the PS button again and it will reconnect to your PC, no re-pairing needed.

#Unpairing a Controller
If you want to pair the controller to a new PC you should unpair the controller first. Simply plug the controller you want to unpair into USB. The "unpair controller" button should appear. Once the controller is unpaired you should see the red LED turn off.

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ControllerPairing/UnpairController.jpg)

#Proceed to the next step
[[PSMove-Magnetometer-Calibration]]