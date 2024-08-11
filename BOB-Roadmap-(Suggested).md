### BOB Roadmap (only as a guide or suggestion for the moment) 

#### This should definitely be viewed as a list and not in any specific order, its very much work in progress and in no way definitive at all.

#### Software

1. v1.5
   1. Performance
      1. Code refactor i.e. move domain logic into a lib
      1. Node performance improvements mainly with large chunks of data i.e. images
   1. Multi Camera Support
      1. [Support multiple AllSky cameras](https://github.com/bobcamera/bobcamera/issues/169)
      1. What are the thoughts on Stereo Vision?
      1. Consider giving the end user the choice of recording the original video after privacy mask is applied, or the video with the bounding boxes on it. **We can't do this, we have to honour the privacy mask if it exists. If there is a privacy mask set then it will be applied at origin, no exceptions.**
   1. Config refactor
      1. Better approach to configuration
   1. ARM Architecture Support
      1. Currently we do not support ARM, this should be a simple build config change but we would need test resource to confirm this.
   1. Hardware Acceleration Support
      1. We are going to provide GPU (Nvidia) support for some of the more process intensive operations.
3. PTZ (Onvif)
   1. [PTZ Centering Feature (v2): Manual Selection of Track for Centering](https://github.com/bobcamera/bobcamera/issues/111)
   1. [PTZ Centering Feature (v2): Indicate Selected Track on Fisheye Frame](https://github.com/bobcamera/bobcamera/issues/110)
   1. [Bob User Interface (v2): UI Control PTZ to Fisheye Manual Calibration](https://github.com/bobcamera/bobcamera/issues/106)
   1. [Bob User Interface (v2): UI Control PTZ to Fisheye Calibration](https://github.com/bobcamera/bobcamera/issues/105)
   1. [Bob User Interface (v2): UI Control PTZ from Fisheye Image onclick](https://github.com/bobcamera/bobcamera/issues/104)
   1. [Bob User Interface (v2): UI Control PTZ](https://github.com/bobcamera/bobcamera/issues/103)
   1. [Bob_Motioncontrol (v2): Creation of a Reachability test and trajectory selector for centering](https://github.com/bobcamera/bobcamera/issues/100)
4. [Classification](https://github.com/bobcamera/bobcamera/issues/37)
   1. Identify targets to exclude or ignore
5. Additional sensors
   1. GPS
   1. Magnetometer