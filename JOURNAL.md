## December, 8, 2026: Day 1 -- overview

Today is day one the cubesat!! woo woo lets get excited. i will be making desktop version of a cubesat (10cm^3) and how they point themselves. If not known, a cubesat is a small version satellite in a cube shape. In space, there is nothing around to push back, so satellites and cubesats alike turns by trading angular momentum with something inside. There will be 3 motors rotating heavy flywheels on the x,y, and z, axis respectively. Turning a wheel faster in one way, makes it turn another way. This provides a full 3-axis control, any combination of wheel torques turns the cube in any direction needed. As of now hardware is TBD, but will likley use an ESP32-S3.

When Done: See 90° turn and watch it slew and settle. It will hold its point after a poke. Will have accurate comparisons to the simulation.

Limits: Wheels have a top speed -- maxxing out the wheel means losing control. Testing on Earth will have gravity, so will have to find a way to test -- idea: hold by string. issue: one axis at a time. 

CubeSat Example:

<img width="250" height="196" alt="Ncube2" src="https://github.com/user-attachments/assets/390e727f-ddaa-48a8-a7a1-9f61412fac8c" />


**Total time spent: 30min**
