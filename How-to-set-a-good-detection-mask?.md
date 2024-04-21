Bob's expertise lies in the sky, not the forest :deciduous_tree: so one of the first things you should is make a detection mask to exclude anything in the field of view that is not sky, like bushes, branches. Also, buildings, cranes, roads etc.

In the bad example that follows from our test camera you can see a detection mask has been created that encompasses the sky available from the windowsill. However, the user cleverly avoided the tree leaving plenty of room for movement from the tree in the wind.

Given less than half the frame is not sky Bob will cleverly skip these pixels and will not feed them into the image processing pipeline saving some of those precious CPU cycles for more important tasks, like tracking actual flying objects. So, when setting up Bob, remember: the sky's the limit, but the ground is off-limits! 🌌

Please note you should only need to make a detection mask once, unless you change the frame size setting / resolution on your camera

![mask](https://github.com/bobcamera/bobinstall/assets/2994774/5fa6c3e0-e8f1-40b2-a354-bed4738f06ca)
