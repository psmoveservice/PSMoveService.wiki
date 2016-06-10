#WORK IN PROGRESS

#Magnetometer Calibration
In order to reliably track the orientation of the controller we need to calibrate the magnetometer (a compass) on the PSMove and record the direction of your local magnetic field. This needs to be done every time you reorient the forward direction of your VR tracking space.

1. Launch the `PSMoveConfigTool` and then open the "Controller Settings" > "Calibrate Magnetometer" dialog
  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Magnetometer/CalibrateButton.jpg)

2. Spin the controller around until the calibration number is 250+
  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Magnetometer/Extents.jpg)
  
3. Press the move button to proceed to the next step. You should then see this:
  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Magnetometer/IdentityPose.jpg)

4. Set the controller down vertically on a flat surface facing the pseye. This will we the reference pose for the controller in your local magnetic field. Note that the pseye isn't actually used (only the blue light will be on).
  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Magnetometer/StabilizationDiagram.png)

5. Once the controller is stable a timer will count down and then sample the magnetometer.
6. Once the sampling is done you can test the orientation calibration.
  ![](https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/Magnetometer/TestOrientation.jpg)
  
7. The calibration file will be saved to 

```
[C:\Users\<username>\AppData\Roaming\PSMoveSerive\xx_xx_xx_xx_xx_xx.json]
        "Magnetometer": {
            "Center": {
                "X": "56.5",
                "Y": "-56",
                "Z": "-109"
            },
            "BasisX": {
                "X": "1",
                "Y": "0",
                "Z": "0"
            },
            "BasisY": {
                "X": "0",
                "Y": "1",
                "Z": "0"
            },
            "BasisZ": {
                "X": "0",
                "Y": "0",
                "Z": "1"
            },
            "Extents": {
                "X": "167.5",
                "Y": "169",
                "Z": "161"
            },
            "Identity": {
                "X": "0.267718643",
                "Y": "0.933811128",
                "Z": "-0.237325698"
            },
            "Error": "13.150588"
        }
```

#What is "Sensor Fusion"?
The PSMove Controller contains a set of sensors collectively referred to an "Inertial Measurement Unit" or "IMU" for short. These data from these sensors is combined together in a process called "Sensor Fusion" to determine how the controller is oriented in space. There are three sensors involved in this process:

* Accelerometer - Measures the direction of gravity
* Magnetometer - Measures the direction of your local magnetic field (basically a 3d compass)
* Gyroscope - Measures the rate at which the controller is rotating about the controller local X, Y and Z axes.

You could track a controllers orientaion just by adding up the deltas from the Gyroscope but there are two problems with this 
