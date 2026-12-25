# Self-Balancing Robot

A two-wheeled robot that stands upright like a Segway and falls over unless its wheels keep correcting. It balances on its own, and we can steer it and drive it forward and backward from a laptop over Wi-Fi.

This was Lab 7 in ME 461, Computer Control of Mechanical Systems, at the University of Illinois Urbana-Champaign, Fall 2026.

Lucas Lombana Arias · Simi Kama · Grace Carsello · Nick Karamanian

<a href="https://www.youtube.com/watch?v=Vw0cQwGXFv0"><img src="workspace/lab7/media/segbot_preview.webp" alt="Sped-up preview: the robot balancing, turning, and driving around the arena floor" width="300"></a>

**[Watch it on YouTube](https://www.youtube.com/watch?v=Vw0cQwGXFv0)** (14 s)

## How it works

The code is C on a Texas Instruments TMS320F28379D LaunchPad. It is all in [`workspace/lab7/lab7_main.c`](workspace/lab7/lab7_main.c).

1. **Measure the tilt, 1000 times a second.** The accelerometer doesn't drift but is slow, and the gyro is fast but drifts. A Kalman filter combines them into one tilt estimate.
2. **Balance, every 4 ms.** The last four samples are averaged. Full-state feedback then turns four values into a motor command. They are the tilt, the tilt rate, the average wheel speed, and how fast the tilt rate is changing.
3. **Steer.** A PID controller works on the difference between the two wheel angles. It adds to one wheel and subtracts from the other.
4. **Drive.** A PI controller compares the wheel speed to the speed we ask for and shifts both wheels together.

Steering and driving are each limited to 4 out of a full motor command of 10, so neither one can overpower the balancing. Both controllers also stop adding to their integral when their command gets too large.

### Gains we ended up with

| Controller | Gains |
|------------|-------|
| Balance (`k1` to `k4`) | -60, -4.5, -1.1, -0.1 |
| Turn PID (`Kp`, `Ki`, `Kd`) | 3.0, 20, 0.08 |
| Speed PI (`KpSpeed`, `KiSpeed`) | 0.35, 1.5 |

We tuned these by hand on the robot.

## Running it

1. Install Code Composer Studio (CCS) 20.5.1.
2. The project uses the TI libraries in our lab repo and looks for them in `C:\lucas16_smridhi3\ME461_repo_lab`, so clone both repos there:

   ```
   mkdir C:\lucas16_smridhi3
   cd C:\lucas16_smridhi3
   git clone https://github.com/lucaslombanaarias/ME461_repo_lab.git
   git clone https://github.com/lucaslombanaarias/self-balancing-robot.git
   ```

3. In CCS, use File → Open Folder and pick `self-balancing-robot\workspace`. Build `lab7` and load it onto the LaunchPad over USB.
4. Keep the robot still for about 4 seconds after it turns on. The blue LED blinks while it calibrates.
5. To drive it, run `workspace/lab7/python/full_client.py` on a laptop on the same network. It needs Python with `matplotlib`, and the robot's IP is `HOST` at the top of the file. `SendValue1` is the speed and `SendValue2` is the turn rate.

## What is ours and what is course code

We wrote the balance, steering, and speed control in `lab7_main.c`, on top of the starter project from the course. The Kalman filter code came with the lab handout, and we added it to our program and tuned it. The laptop program is the one the course provides, with small changes.

The other files in `workspace/lab7` are Texas Instruments and course support code. The course code is at [COECSL/ME461Fall26](https://github.com/COECSL/ME461Fall26), by Dan Block and the ME 461 staff, who also supplied the robot.

The commits here were copied from [ME461_repo_lab](https://github.com/lucaslombanaarias/ME461_repo_lab), which has all seven labs.
