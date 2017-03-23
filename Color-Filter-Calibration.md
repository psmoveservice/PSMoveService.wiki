# Overview
In order to track the PS Move controller with a camera, we need to subtract the colored bulb from the rest of the background. This is done by:

  1. Fetching the source RGB image from the camera
  2. Converting the image into the Hue-Saturation-Value or "HSV" color space
  3. Throw out all pixels that don't fall within the HSV ranges that correspond to tracking color

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/HSVFilter.jpg)

While every controller is set to a known LED tracking color, how each camera actually SEES the tracking color varies dramatically based on the lighting conditions. Therefore the HSV filter values can't just be set to some hard coded presets and be expected to work in all cases. We have to manually adjust the HSV filter to local lighting conditions.

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/HSVRanges.jpg)

Additionally, the exposure and gain camera settings need adjustment depending on lighting conditions to make the the controller's bulb pop. Typically an exposure setting around 16-32 and a gain setting between 50-75 works in many lighting conditions.

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/GainExposure.jpg)

# Manual Color Calibration
The calibration flow works like this:

  1. For each camera listed in "Tracker Settings" menu, select the "Calibrate Tracking Colors" option

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/CameraSelection.jpg)

  2. Make sure the "Video Filter" Mode is set to "BGR"
  3. Adjust the Exposure and Gain so that the controller bulb pops well against the background
  4. With the controller in view **right click** on the center of the bulb. This samples the HSV color value at that point. This will give you a reasonable starting point for the HSV filter.
  5. Switch the "Video Filter" over to "Masked" to see how well the filter is working.
  6. If it looks like the bulb isn't filled in, try adjusting the saturation center value:

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/SaturationAdjustment.jpg)

  7. Once that tracking color looks good move on to the next "Tracking Color" and repeat the process. There are six available tracking color presets: Magenta, Cyan, Yellow, Red, Green, Blue. If you're only going to use two controllers, technically you only need to calibrate the Magenta and Cyan.
  8. Once you have all the colors calibrated, you can optionally save this camera's settings into a profile with the "Save Default Profile Button". This default profile is saved in `C:\Users\<username>\AppData\Roaming\PSMoveService\TrackerManagerConfig.json`
  9. When configuring the next camera you can load the saved profile with the "Apply Default Profile" button. This will likely give a reasonable set of defaults for the next camera if it's lighting conditions are similar.

# Why isn't this automatic?
Ideally this color calibration would be done automatically. PSMoveAPI, the library that inspired this project, does an automatic blink calibration every time tracking is enabled. This process would try and compute an ideal exposure and saturation settings. Unfortunately it was difficult to get this to work in certain lighting conditions with some tracking colors and it was difficult to know how it was failing. So the approach we're starting with in the PSMoveService is to set the HSV filter and camera settings manually and verify that they filter the tracking color correctly. Once we are happy with the manual calibration, we'll move on to making an automatic calibration option work.

# Semi automatic calibration

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/SemiAutoCalibration.jpg)

There are now three options for semi automation: color, controller and tracker. These options effect the behaviour of right clicking on the video feed. When an automation option is enabled that property will be cycled after right clicking.

### Color

The color of the active controller will be set to magenta then it will cycle through all six color presets. While it cycles the color the filter will be set to the color under the mouse cursor so keep the controller and mouse still.

### Controller

The active controller will be switched to the next available controller. This is triggered after the color filter(s) for the current active controller is(are) set.  

### Tracker

The active tracker (camera) will be switched to the next available one. This is triggered after the color filter(s) for the last controller has(have) been set.

# Keyboard Shortcuts

The settings windows can be hidden by pressing the space bar for when they are in the way. This hides all the controls but the important ones can still be used by pressing the key which is indicated in their names with the square brackets.

# Tracker resolution and frame rate

  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/ColorFilter/FrameWidthRate.jpg)

The trackers are set to capture 640x480 (VGA) frames at 40 frames per second by default. This should be good for most cases but these settings can easily be changed to help improve performance (usually to reduce the USB bandwidth requirement). As a rule of thumb one USB root hub has enough bandwidth for two VGA feeds at 60 fps each (or three at 40fps each, etc ...). 

The 320x240 option (QVGA) is not meant for normal use. It is intended to be used with 5+ cameras (which is not currently possible) and other experimentation.

Frame rates available for VGA range from 2 to 75 fps and from 2 to 187 fps for QVGA. These settings (along with most others) are saved in the cameras' PS3EyeTrackerConfig_ps3eye_bX_pX.json files. If they are set too high the config tool will hang and so it won't be possible to lower them. In this situation manually edit the json files with a text editor instead (or simply delete the json files).

# Proceed to the next step
[[Tracker-Pose-Calibration]]