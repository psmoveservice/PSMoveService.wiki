Frequently Asked Questions

##General


##MultiCam
### With multi-cam support is it possible to set it up similar to the Lighthouse system for full 360 degree tracking?
Yes and no. The multicam calibration tool, older version shown [here](https://www.youtube.com/watch?v=33cWRaCC9hU), allows you to compute the positions of multiple PS3EYE camera connected to your PC. When two cameras see a controller you can triangulate the position to get better depth sensing. More cameras also give you better tracking area, which is a bit narrow for the PS3EYE (75 degree FOV). However there are some definite limitations:

1. The PS3Eye camera has a resolution of 640x480, which effectively limits the max tracking distance to between 5-6 feet depending on lighting conditions
2. In practice with multiple cameras attached to your PC it's very easy to saturate the bandwidth on your usb bus. As a rule of thumb you should have no more than two cameras per root usb hub. You can tell how many usb root hubs you have in windows by going to the device manager and and Looking under the "Universal Serial Bus controllers" section. Keep in mind that an Oculus tracker is also a camera that will eat up quite a bit of USB bandwidth as well. I once managed to get 5 cameras running at once on my PC but that involved a lot of shuffling around USB ports and experimenting.
3. Each camera has it's own set of lighting settings to be adjusted. Right now this process is pretty manual, see video [here](https://www.youtube.com/watch?v=1eKVqyo52IA). So the more cameras you add the more of a configuration pain you're signing up for.

So basically all of this is to say, yes it possible to get full 360 degree tracking, but it's not a trivial amount of setup and even once it works it won't be anywhere near as good as the Vive. So make sure to calibrate your expectations accordingly.

##HMD

##Unity

##UE4