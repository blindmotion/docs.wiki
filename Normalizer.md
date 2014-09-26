A phone may be oriented differently in space. Like this:

![](https://github.com/blindmotion/docs/blob/master/pics/snapshot2.png)

or like this:

![](https://github.com/blindmotion/docs/blob/master/pics/snapshot3.png)

The values of sensors will be different for those two cases. Taking into account the gravity of Earth, the accelerometer sensor will show (x: 0, y: 1: z: 0) in the first case and (x: 0, y: 0: z: 1) in the second. Normalized value should show (x: 0, y: 0: z: 1) in both cases. The algorithm will find out current orientation of the phone relative to the ground and rotate axes.

For gyroscope the same rule must be applied. Whenever the phone rotates, the algorithm will show rotation relative to the ground, no matter what angle the phone has.