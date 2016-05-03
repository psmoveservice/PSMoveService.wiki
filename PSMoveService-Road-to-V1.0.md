# PSMoveService 1.0 TODO
This outlines at a high level the set of work to do to get PSMoveService to a 1.0 release. Almost all of this remaining work is additive to what we have now with the exception moving the filtering and prediction code to the client library. My reasoning for moving the filtering and prediction code to the client is two-fold:

  * It cuts down on the amount of network back and forth we have to do between the config tool and the service because more of the calibration state can live purely in client side config
    + Magnetometer calibration
    + Camera intrinsic matrix
    + Camera extrinsic matrix
  * It makes easier in the future to support a client connecting to multiple services
    + controller + trackers on one service
    + trackers on another service
    + fusion of results takes place on the client
    + The [VRTracker Library](https://github.com/JulesThuillier/VrTracker) basically does this
    
**NOTE** I'm not married to moving the fusion work to the client. If you think this is a terrible idea, this plan can be refactored back into doing the fusion work on the service.
    
## PSMoveService
By moving the the filtering and prediction functionality to the client, the major remaining work on the service reduces to tracking and networking blob state to the client.

###TrackerView
  * **Network Request** Set tracker camera control parameters (exposure, brightness, etc)
  * **Network Request** Turn on/off tracking for a controller    
    + Flags a controller as tracked      
  * For each tracker: Iterate thru all tracked controllers and find blob
  * Publish tracked blobs via UDP DeviceDataFrame
    + x/y pixel position
    + pixel radius
    + source tracker id
    + controller id
  
### ServerControllerView
  * Assign tracking color to a controller
  * Remove filter and prediction code from controller view (moved to client)
  * Remove magnetometer calibration state (moved to client)
    
## PSMoveClient
Despite the the fusion work happening on the client, the public facing client API should remaining largely the same. The one major change I want to make is to get rid of the callback functions for the async requests and instead switch to a result polling model similar to how OpenVR.

  * Remove callbacks from client API, [Issue #20](https://github.com/cboulay/PSMoveService/issues/20)
     + Switch all async event callback functions over to poll_next_event() style
     + This is more thread safe for clients and is easier to Marshal into C#
     
     ```c++
            // Process OpenVR events
            vr::VREvent_t event;
            while (m_pVRSystem->PollNextEvent(&event, sizeof(event)))
            {
                processVREvent(event);
            }
      ```
      
  * Position Filter (currently exists as a pass-thru filter only)
   + Move over to the PSMoveClient DLL (not publicly exposed)
   + Used by the ClientControllerView 
   + Implement missing filter types (LowPass, Kalman)
  * Orientation Filter
   + Move over to the PSMoveClient DLL (not publicly exposed)
   + Used by the ClientControllerView 
  * ClientControllerView
    + Gather latest received blob positions
    + Compute 3D position
      - Port over multicam Position triangulation from my fork of psmoveapi. See implementation discussion [here](https://github.com/HipsterSloth/psmove-unity5/issues/18).
      - Fallback to blob radius -> Z-distrance method for one camera
    + Apply position and orientation filtering
    + Apply prediction
        - Compute prediction using the historical data stored in the position and orientation filters          
 
## PSMoveConfigTool
The config tool needs several calibration and setup tools ported over from psmoveapi. The most complicated ones are the old and new camera pose calibration tools that determine the location ofthe PS3EYE tracking cameras. All of the existing parts of the config tool will need some love too.

### Calibration Tools
  * Intrinsic Matrix
    + Port over the tracker_camera_calibration tool from psmoveapi
    + Save the intrinsic matrix to a config file
  * Extrinsic Matrix (HMD coregistration)
    + Port over the visual_coregistration_tool from psmoveapi
    + Save the extrinsic matrix to a config file
  * Extrinsic Matrix (Calibration Mat)
    + Port over the visual_tracker_setup from psmoveapi (see https://youtu.be/33cWRaCC9hU)
    + Save the extrinsic matrix to a config file
  * Controller Color Selection
    + Add a config panel in the controller settings to select a tracking color
    + Requests a list of available colors from the server
    + Updates selected color of the controller on the server
    + Server saved tracked color to the controller config
  * Exposure Calibration
    + Port over the tracking blink calibration 
    + Add as a config tool for a selected tracker in the config tool
    
#OpenVR Plugin
In order to make the PSMoveService broadly usable I think it makes the most sense to create an OpenVR plugin. This will expose the psmove controllers and the ps3eye trackers to SteamVR. Fortunately Valve has already provided a reference driver for the Razer Hydra so it should be pretty straight forward to adapt a plugin that connects to PSMoveService instead.

  * Implement `vr::IServerTrackedDeviceProvider`
    + Owner if the ClientPSMoveAPI instance
  * Implement `vr::IClientTrackedDeviceProvider`
    + Mostly no-ops on stuff, related to HMD operation
    + See [vr::ITrackedDeviceServerDriver-Overview](https://github.com/ValveSoftware/openvr/wiki/IClientTrackedDeviceProvider_Overview)    
  * Implement `vr::IServerTrackedDeviceProvider`
    + Does the bulk of the work updating and posting data about the controllers
    + See [vr::ITrackedDeviceServerDriver-Overview](https://github.com/ValveSoftware/openvr/wiki/vr::ITrackedDeviceServerDriver-Overview)