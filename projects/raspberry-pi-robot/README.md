# Raspberry Pi Robot

**Team capstone · Seneca Polytechnic · Fall 2025**

I co-built a mobile robot that an operator could drive from a browser while watching live video. The same dashboard displayed distance readings and system status so we could see what the robot was doing during a test.

## How it worked

- The Raspberry Pi ran ROS 2 nodes for movement, the camera, and ultrasonic distance sensors.
- The Node-RED dashboard sent drive commands and displayed the camera feed, distance readings, and status over the local network.
- The camera feed let the operator steer the robot without being next to it.

## What I tested

I tested the dashboard controls and checked whether video delay made remote driving difficult. We verified that each direction button produced the expected movement and that the stop command reset the movement values to zero. The video feed was responsive enough to drive the prototype during indoor testing.

We also had to make the camera, sensor, and drive components use consistent ROS 2 topic names. Testing each dashboard control against the robot’s response helped us catch where those components disagreed.
