Welcome to the PSMoveService wiki!

#Getting a build
 * [Prebuilt Releases](https://github.com/cboulay/PSMoveService/releases)
 * [[Building from source]]

#Initial Setup Video
YouTuber [VirtuallyChris](https://www.youtube.com/channel/UCeHc0xNYWSSoS1aBZ_xmDbw) has put together this really excellent setup video:

[<img src="https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/setup_video_image.png">](https://www.youtube.com/watch?v=XiLYa1EZL04)

https://www.youtube.com/watch?v=XiLYa1EZL04

All of the steps in the video are also listed in the following section, but it's probably best to watch the video first to get a sense of what's involved.

**NOTE** The HMD calibration alignment info in this video is out of date. You no longer place the HMD on the calibration mat in the final stage of the camera pose tool. Instead you now are prompted in the SteamVR compositor with this [overlay](https://github.com/cboulay/PSMoveService/blob/master/src/openvr_plugin/resources/overlays/need_alignment_gesture.png?raw=true) asking you to hold the controller to your face and then press start+select. This will align the HMD and PSMove tracking spaces (hopefully).

#Initial Setup Documentation
The following sections outline how to setup the PSMoveService for use on Win10 or OS X.

1. [[Hardware-Purchase-List]]
2. [[Camera-Hardware-Setup]]
3. [[HMD Config]]
4. [[PSEye-Software-Setup-(Windows)]] 
  + No setup necessary for OS X or Linux
5. [[PSMove Bluetooth Pairing]] 
6. [[PSMove Magnetometer Calibration]] 
7. [[Color Filter Calibration]] 
8. [[Tracker Pose Calibration]]
9. [[Steam VR Setup]]

#Troubleshooting
[[Troubleshooting-(Windows)]]

# Programmer's Notes
[[PSMoveService:-Programmer's-Notes]]

[[ClientPSMoveAPI:-Programmer's-notes]]

[[PSMoveProtocol]]

[Alex's Notes on the PSMove HID Protocol](https://github.com/nitsch/moveonpc/wiki/Calibration-data)

#Attribution
Special thanks to the following people who helped make this project possible:
* Thomas Perl and his [psmoveapi](https://github.com/thp/psmoveapi) project which laid the groundwork for this project.
* Alexander Nitsch and his work on [psmove-pair-win](https://github.com/nitsch/psmove-pair-win) that enabled psmove controller pairing over Bluetooth on Windows. Alex also did nearly all of the investigation into the PSMove communication protocol.
* Eugene Zatepyakin and his [PS3EYEDriver](https://github.com/inspirit/PS3EYEDriver) project which enabled access to the PS3Eye camera.
* Ritesh Oedayrajsingh Varma and his work on [PS3EYEDriver](https://github.com/rovarma/PS3EYEDriver) enabling improved camera polling performance (consistent 60fps)
* Frédéric Lopez and his work on [PS-Move-Setup](https://github.com/Fredz66/PS-Move-Setup) that enabled co registration of  and HMD with the PSMove.