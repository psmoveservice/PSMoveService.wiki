#Overview

There are many different ways to get the PS Eye working on a Windows PC. This is pretty confusing, so expect to be confused.

Driver | Cost | Notes
--- | --- | ---
**IPISoft PS3EYEDriver** | Free | Exposes the camera as a DirectShow object so can be used easily by this and other software (e.g. Skype, I think, no guarantees). Supports multiple cameras. The most easy PSEYE driver setup !
**PS3EYEDriver** | Free | Wraps libusb. Open source and continues to be worked on so sometimes can be flaky. Supports as many cameras as there is bandwidth for. Instructions are below.
**CL Eye Platform Driver** | $2.99 USD | Exposes the camera as a DirectShow object so can be used easily by this and other software (e.g. Skype, I think, no guarantees). Only supports one camera.
**CL Eye Platform SDK** | $4.99 USD | Supports multiple cameras. Only works if you use your own (non-redistributable, developer version) CLEyeMulticam.dll. Delete the dll that comes with PSMoveService to use the DLL that gets installed with the SDK.
**CL Eye redistributable + registered camera** | $?? USD * n_cameras | Apparently, after you register your cameras, the redistributable CLEyeMulticam.dll that we supply works. I don't think I ever correctly registered my camera so I don't know if it actually works.

The instructions below apply to our customized version of the [PS3EYEDriver wrapper](https://github.com/HipsterSloth/PS3EYEDriver/tree/psmoveservice) around [libusb](http://libusb.info/). For this service to work you will need to use a PS Eye camera and that camera will need to be installed on your system using libusb. Installation steps follow below.

#Setup the camera drivers
## IPIsoft PSEYE Driver Installation

The instalation is very simple, just download the driver for your Windows OS architecture and all PSEYE Cameras should be recognized. IPISoft is a software for Motion Capture Full Body system, so the designed of this pseye driver and the main objective is not for the use with the PSMoveService that is a opensource software, do not spam the support of IPISoft with questions about this driver, use at your own risk.

Downloads:

64-bit OS:

http://files.ipisoft.com/drivers/PlayStation3_Eye_iPi-x64.msi 

32-bit OS:

http://files.ipisoft.com/drivers/PlayStation3_Eye_iPi-x86.msi 

Result in 'Device Manager'

![](http://i.imgur.com/4Kdyp96.jpg)

Source info: 
http://docs.ipisoft.com/User_Guide_for_Multiple_PS_Eye_Cameras_Configuration 

Note: If you want to use other free driver continue reading the installation tasks bellow.

##Pre-Install
Download UsbDeview from [Nirsoft.net](http://www.nirsoft.net/utils/usbdeview-x64.zip). This is a handy utility for showing all connected usb devices attached to your system and what drivers they are running. Once downloaded, launch `usbdeview.exe`.

1. After you have plugged in the PS Eye camera you should see entries for the camera and the microphone of the ps3 eye.
    * The cameras take a lot of USB bandwidth. This is especially a concern if using more than one camera. We have some tips [here](https://github.com/cboulay/PSMoveService/wiki/Troubleshooting-(Windows)#general-weird-camera-behavior-clean-camera-driver-reinstall) on how to manage your camera-connections. Also see [what Oculus has to say](https://www.oculus.com/blog/oculus-roomscale-balancing-bandwidth-on-usb/) on the matter.
2. Under the "service name" column for the camera you should see "usbccgp" for the camera device and "usbaudio" for the audio device. 
  a. If you don't see "usbccgp" for the camera, right-click on the entry with the purple dot and select "uninstall selected devices", after which, unplug the ps3eye camera, and then plug it back in.
3. Close usbdeview

![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/USBCameraPreInstall.jpg)

## Installing the libusb drivers
Download the Zadig usb utility from [here](http://zadig.akeo.ie/). This is another handy usb utility for installing custom usb drivers. In our case we're going to use it to install the libusb driver over the top of the default Windows driver for the PS Eye camera. Once downloaded, Launch `zadig_2.2.exe`. 

1. From the options menu launch select "List all devices"
2. From the device list drop down select "USB Camera-B4.09.24.1 (Interface 0)"
3. From the driver drop down select "libusb-win32 (v 1.2.6.0)"
4. Click the Install Driver option
5. There should be a few second delay and then it should say "driver installed successfully"

![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ZadigInstall.jpg)

##Post-Install
1. Launch `usbdeview.exe` again.
2. You should now see an entry in the "service name" column for the PS3Eye camera that says "libusb0"
  a. If you don't see "libusb0" for the camera, right-click on the entry with the purple dot and select "uninstall selected devices", then unplug the ps3eye camera, then plug it back in, and try reinstalling the lib usb driver.
3. Close usbdeview

![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/USBCameraPostInstall.jpg)

### Testing
Now that the camera drivers are installed you should be able to run `test_camera.exe` and see a video feed (640x480/60Hz) for each camera you have plugged in (up to 3 cameras max).

If `test_camera.exe` closes immediately, or the video feed is stuck on a solid color, don't panic. This is sadly a common occurrence, especially on a initial setup. It's quite likely that you have to [do some driver shenanigans in zadig](https://github.com/cboulay/PSMoveService/wiki/Troubleshooting-%28Windows%29#cameras-arent-showing-up-using-libusb-driver) to make this work. 

If that worked the first time, please take a moment to celebrate your good fortune. Then launch `PSMoveService.exe`. You should see messages about any attached cameras getting opened in the log window.

Then launch the `PSMoveConfigTool.exe` and open the "Tracker Settings" and "Test Video Feed" sub menu. If your camera is set up properly then this should show you the images from the camera at 640x480/60Hz. While you have the video feed up, it's also a good time to grab the move controller and see if the frame encompasses enough of your intended interaction area with the controller.

Also when the PS Eye camera is recording you should see the red LED turn on. Sometimes this light will get stuck on in the event of an application crash. Most of the time it won't matter, but you can reset the camera simply by unplugging it and then plugging it back in again.

![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Recording.jpg)

#Proceed to the next step
[[PSMove-Bluetooth-Pairing]]