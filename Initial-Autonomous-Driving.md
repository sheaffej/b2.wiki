_13 Aug 2018_

Today I ran the first real test of B2 driving autonomously using the new Pilot node and the initial obstacle avoidance planner. Until now, I had been using unit and node-level integration tests and ROS tools (Topic Monitor, Pose Viewer, tf_echo, etc) to make sure all the "autonomous" version nodes were working properly. And the last real test on the B2 robot was a teleoperation test where I was controlling B2 using a joystick and my laptop.

I was very pleased with the initial results! Below is the video of the initial autonomous test.

(Click picture below to view in YouTube)

[![B2's initial autonomous driving video](https://img.youtube.com/vi/EFLEaKHsunI/0.jpg)](https://www.youtube.com/watch?v=EFLEaKHsunI)

This test used the code as of commit: [e944f0a](https://github.com/sheaffej/b2/tree/e944f0a4f20038805e9b6f8c4cdf259ed273e4da)

The Pilot node uses a fairly simple, initial obstacle avoidance planner that follows this algorithm:

![One Sensor Obstacle Navigation](https://github.com/sheaffej/b2/raw/master/design/Obstacle_Navigation-One_Sensor_Flow.png)

As this was the initial robot test, there are clearly lots of things that need improvement. 

For example:
* The turning rate is too slow
  * And it seems the motors are not getting enough voltage from the low QPPS to move B2 when it gets alongside a wall in a corner
* Sometimes B2 stops far from an obstacle, and sometimes it hits the obstacle just before stopping
  * But I'm pleased that it doesn't continue to try to drive when up against the obstacle
  * I suspect there is a timing delay between when the `ir_sensors` node detects the obstacle, to when the `pilot` node sends commands to the `base` node, and then to the `roboclaw_driver` node
  * Maybe need to increase the loop_hz in the nodes
* B2 is not driving very straight, which will really throw off its odometry
  * I may need to spend some more time calibrating the Roboclaw PID controller so that a specific QPPS results in the right motor speed