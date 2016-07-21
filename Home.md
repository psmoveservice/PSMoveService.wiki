Welcome to the PSMoveService wiki!

#Getting a build
 * [Prebuilt Releases](https://github.com/cboulay/PSMoveService/releases)
 * [[Building from source]]

#Initial Setup Video
YouTuber [VirtuallyChris](https://www.youtube.com/channel/UCeHc0xNYWSSoS1aBZ_xmDbw) has put together this really excellent setup video:

[<img src="https://raw.githubusercontent.com/cboulay/PSMoveService/master/docs/setup_video_image.png">](https://www.youtube.com/watch?v=XiLYa1EZL04)

https://www.youtube.com/watch?v=XiLYa1EZL04

All of the steps in the video are also listed in the following section, but it's probably best to watch the video first to get a sense of what's involved.

**PLEASE DO NOT REPOST THIS VIDEO**. I know some of you love to re-post this stuff on /r/oculus or other sites and I appriciate your enthusiasm. But this video is intended to help people who have discovered this project get started, **NOT** to advertise this project. PSMoveService still has several major features in development and is **NOT** ready for broad adoption. By widely broadcasting this service in its current state we get overwealmed with support requests which make it more difficult for us complete the work we have left. We've held back on posting this setup video for a while for this reason, but enough people were having difficulty with the setup that I felt it was doing more harm than good to not make it available to people trying to use this service now. Thank you for your patience and support.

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