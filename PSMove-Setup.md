##TODO - Not done porting over docs from psmove-unity5

#Overview
Fair warning: This is probably the most frustrating phase of setup for psmove controller. Fortunately, once you get the controller paired and tracking settings correct, the tracking experience is usually pretty stable.

#Install Bluetooth Adapter
1. Plug in the ASUS-BT400
2. Let windows recognize it
3. Install the bluetooth driver that comes on the CD
4. There should be a bluetooth icon that shows up on your task tray

#Pairing Controller
Getting the PSMove controller to pair and connect on Windows has traditionally been very difficult. There has been a lot of progress recently in improving this process, but it is not yet streamlined.

Plug the controller into the computer via the mini-USB cable. Run `Assets\Plugins\x86_64\psmovepair.exe`. This will write the computer's Bluetooth address to the controller but will ultimately fail in establishing the connection. Follow the on-screen instructions but you will be pressing Ctrl+C before the LED is solidly lit.

Then run `Assets\Plugins\x86_64\psmove-pair-win.exe` to complete the pairing process and to attempt connection. During this process you will have to press the PS button on the front of the controller (3-10 times) until the program reports pairing successful. You should now be able to unplug the controller from the USB port and remain connected by bluetooth. In the future, when you turn on your computer it should not be necessary to run either of these applications again. You should just have to press the PS button on the controller and it will be connected.

#Magnetometer Calibration
1. Launch the `PSMoveConfigTool` and then open the "Controller Settings" > "Calibrate Magnetometer" dialog

TODO

2. Spin the controller around until the calibration number is 250+
3. Press the move button to proceed to the next step. You should then see this:

TODO

4. Set the controller down vertically on a flat surface facing the pseye. This will we the reference pose for the controller in your local magnetic field. Note that the pseye isn't actually used (only the blue light will be on).

TODO

5. Once the controller is stable a timer will count down and then sample the magnetometer.
6. Once the sampling is done the application should close automatically.
7. The calibration file will be saved to `C:\Users\<username>\AppData\Roaming\PSMoveSerive\xx_xx_xx_xx_xx_xx.json`

#Testing PSMove Calibration
TODO

#Testing Tracking
TODO