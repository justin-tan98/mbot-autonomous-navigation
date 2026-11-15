# The A-maze-ing Race Project
The project combines embedded programming, custom sensor circuits and hardware integration to navigate a maze and execute colour-based movement instructions.

## **Project Objective**

The challenge was to develop an mBot that travels through corridors, detects waypoint markers, identifies coloured paper and performs the corresponding manoeuvre.

The robot follows instructions encoded at waypoints rather than building a map or calculating a route.

## **Project Requirements**
The assignment required the robot to:

- Drive as straight as possible between waypoints.
- Use an ultrasonic sensor on one side and a custom infrared proximity sensor on the other to avoid wall contact.
- Detect black waypoint strips and stop before reading the colour beneath the robot.
- Execute the movement associated with each recognised colour.
- Complete successive turns without relying on another black strip to trigger the second turn.
- Cope with missing side walls and previously unseen maze layouts.
- Stop completely and play a celebratory tune when white paper marks the finish.

Calibration had to be completed before evaluation, and additional commercial sensors beyond those supplied were not permitted.

## **Waypoint Instructions**
| Detected colour | Required action |
| --- | --- |
| Red | Turn left |
| Green | Turn right |
| Orange | Turn 180° within the same grid |
| Pink | Make two successive left turns across two grids |
| Light blue | Make two successive right turns across two grids |
| White | Stop and play the finishing tune |





