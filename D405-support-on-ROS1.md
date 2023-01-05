D405 is not officially supported by realsense-ros for ROS1

The original commit with support comes from:
- https://github.com/IntelRealSense/realsense-ros/pull/2297
- https://github.com/IntelRealSense/realsense-ros/issues/2290

# Known Issues

## Setting different Depth & RGB resolution

D405 has only two RGB sensors for stereo
- unlike say D415/D435/D455
  - which have 2x infrared for stereo + RGB + infrared projector

Setting different resolution for depth and RGB
- doesn't make much sense
- doesn't result in immediate error
- but you may get corrupted data

![image](https://user-images.githubusercontent.com/9095769/210751349-f76f5e9f-2d33-4333-bd02-5eb1f3ba0055.png)

So just keep depth & RGB resolution the same.