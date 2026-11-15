# The A-maze-ing Race Project

A team robotics project completed for CG1111A Engineering Principles and Practice I at the National University of Singapore.

The project combines embedded programming, custom sensor circuits and hardware integration to navigate a maze and execute colour-based movement instructions.

<p align="center">
  <img src="images/Overview%20of%20the%20mBot.jpg" alt="Our assembled mBot" width="650">
  <br>
  <em>Our team's assembled mBot with custom sensors and wiring.</em>
</p>

## Project Objective

The challenge was to develop an mBot that travels through corridors, detects waypoint markers, identifies coloured paper and performs the corresponding manoeuvre.

The robot follows instructions encoded at waypoints rather than building a map or calculating a route.

## Project Requirements

The assignment required the robot to:

- Drive as straight as possible between waypoints.
- Use an ultrasonic sensor on one side and a custom infrared proximity sensor on the other to avoid wall contact.
- Detect black waypoint strips and stop before reading the colour beneath the robot.
- Execute the movement associated with each recognised colour.
- Complete successive turns without relying on another black strip to trigger the second turn.
- Cope with missing side walls and previously unseen maze layouts.
- Stop completely and play a celebratory tune when white paper marks the finish.

Calibration had to be completed before evaluation, and additional commercial sensors beyond those supplied were not permitted.

## Waypoint Instructions

<table align="center">
  <thead>
    <tr>
      <th align="center">Detected colour</th>
      <th align="center">Required action</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">Red</td>
      <td align="center">Turn left</td>
    </tr>
    <tr>
      <td align="center">Green</td>
      <td align="center">Turn right</td>
    </tr>
    <tr>
      <td align="center">Orange</td>
      <td align="center">Turn 180° within the same grid</td>
    </tr>
    <tr>
      <td align="center">Pink</td>
      <td align="center">Make two successive left turns across two grids</td>
    </tr>
    <tr>
      <td align="center">Light blue</td>
      <td align="center">Make two successive right turns across two grids</td>
    </tr>
    <tr>
      <td align="center">White</td>
      <td align="center">Stop and play the finishing tune</td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="images/waypoint-turns.png" alt="Five waypoint turn types" width="850">
  <br>
  <em>Source: CG1111A project guide, Figure 1, page 2.</em>
</p>

## Hardware and Tools

- Makeblock mBot with mCore controller
- Arduino IDE and Arduino C++
- Ultrasonic distance sensor
- Line sensor for black-strip detection
- Custom IR proximity sensor
- Custom colour sensor using red, green and blue LEDs with an LDR
- HD74LS139P decoder
- L293D driver for the IR emitter
- Breadboard circuits and RJ25 adapters

The decoder allows two control pins to select the three colour LEDs and the IR emitter, leaving two analogue inputs available for sensor readings.

### Robot and Sensor Assembly

<p align="center">
  <img src="images/pictures%20of%20the%20mBot.jpg" alt="Robot views and custom sensor circuits" width="550">
  <br>
  <em>Side, underside and top views, together with the custom IR proximity and colour-sensing circuits.</em>
</p>

## Our Implementation

### Wall-Based Navigation

The robot uses an ultrasonic sensor on the left and a custom IR proximity sensor on the right to guide movement between waypoints.

Proportional steering adjusts the motor commands according to sensor readings. An ultrasonic deadband reduces unnecessary corrections near the target distance.

Very close wall readings can trigger emergency avoidance manoeuvres. Separate trigger and release thresholds prevent repeated activation before the robot has moved clear.

### IR Sensor Processing

The program measures the IR receiver with the emitter switched off and then switched on.

The difference between these readings reduces the contribution of ambient IR that remains approximately constant between measurements.

Settling delays are included before sampling. Rapid lighting changes and receiver saturation remain possible sources of error.

### Colour Detection

The sensor illuminates the paper sequentially using red, green and blue LEDs.

For each colour channel, the program:

1. Waits for the LDR reading to settle.
2. Averages multiple samples.
3. Normalises the result using stored white and black calibration readings.
4. Applies classification thresholds to identify the paper.

A black-paper enclosure reduces ambient-light interference. If no colour rule matches, the robot remains stopped and repeats the measurement.

### Software States

<table align="center">
  <thead>
    <tr>
      <th align="center">State</th>
      <th align="center">Behaviour</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>DRIVING</code></td>
      <td align="center">Navigate between waypoints with wall correction and emergency avoidance</td>
    </tr>
    <tr>
      <td align="center"><code>CHECKING_COLOUR</code></td>
      <td align="center">Stop, classify the colour and execute the corresponding action</td>
    </tr>
    <tr>
      <td align="center"><code>LEAVING_STRIP</code></td>
      <td align="center">Move away from the handled waypoint while preventing repeated detection</td>
    </tr>
  </tbody>
</table>

During `LEAVING_STRIP`, wall correction remains active, while black-strip stopping and emergency turning manoeuvres are disabled.

Normal driving resumes after both line sensors have detected white continuously for 60 ms.

### Turning

Turns use calibrated motor commands and durations.

For pink and light-blue instructions, the robot performs the first turn, travels one grid with wall correction and performs the second turn without waiting for another black strip.

For orange, stationary sensor readings determine whether to begin the 180° turn to the left or right. Invalid or conflicting readings cause the robot to remain stopped and retry.

## Testing Environment

<p align="center">
  <img src="images/maze%20overview.jpg" alt="Physical maze used for testing" width="550">
  <br>
  <em>Maze containing corridor walls, black waypoint strips and coloured instruction papers.</em>
</p>

### Assignment Maze Illustration

<p align="center">
  <img src="images/sample-maze.png" alt="Example maze from the project guide" width="750">
  <br>
  <em>Source: CG1111A project guide, Figure 16, page 15.</em>
</p>

This is an assignment illustration, separate from the physical maze photographed above.

## Demonstration Videos

The following recordings document development and demonstrations:

- [mBot in the maze](images/mBot%20in%20maze.mp4)
- [Initial avoidance run](images/Initial-avoidance-run.mp4)
- [Wall avoidance run](images/wall-avoidance-run.MOV)
- [Light-blue waypoint demonstration](images/blue-colour-turn.MOV)
- [Orange waypoint demonstration](images/orange-colour-turn.mp4)
- [Pink waypoint demonstration](images/pink-colour-turn.MOV)

## My Contribution

As part of the team, I:

- Developed the overall navigation algorithm and robot code.
- Designed and refined the colour-sensor shielding.
- Arranged the robot's wire management and assisted with hardware integration.
- Contributed to troubleshooting and the technical report.

My teammates contributed chassis assembly, circuit and wiring design, resistor selection, sensor calibration, movement tuning, troubleshooting and report preparation.

## Engineering Challenges

- Reducing weaving and drift through proportional steering.
- Preventing repeated emergency manoeuvres through separate trigger and release thresholds.
- Handling missing side walls without steering towards large ultrasonic readings.
- Reducing ambient IR interference through emitter-off and emitter-on measurements.
- Improving colour-sensor shielding without displacing components or obstructing movement.
- Preventing the same black strip from triggering multiple waypoint actions.

## Current Limitations

- Turns use calibrated durations without feedback confirming the final angle.
- Colour classification depends on calibration and operating conditions.
- Blocking actions can delay recognition of the restart button.
- The 180° turn uses initial sensor readings to select a direction but does not continuously monitor clearance during rotation.
- The robot follows colour-based instructions rather than mapping the maze or calculating a route.

## Team Repository

[View the team project repository](https://github.com/Vannsarsxh/CG1111A_PROJECT)

This page documents a group coursework project and identifies my individual contributions.

Assignment requirements and guide illustrations are attributed to The A-maze-ing Race Project 2026 brief. Implementation details are based on our team report.



