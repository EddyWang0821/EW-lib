
## Configuration

Modify robot configurations in [robot-config.cpp](./src/robot-config.cpp).

Modify robot specifications, chassis sensors, odometry, and auton settings in [chassis-config.cpp](./src/chassis-config.cpp).

> [!TIP]
>
> For more details, check [configuration tutorial](./configuration.md).

> **Dev Note:**
>
> Some dummy sensors will cause error (crash) if you read its value immediately after starting the program.<br>
> Examples: Optical shaft encoder, Inertial sensor


## About

My main control program is organized into the categories [`Autonomous`](./include/Autonomous/), [`Controller`](./include/Controller/), [`Mechanics`](./include/Mechanics/), and [`MatchSequence`](./include/MatchSequence/).

The utility functions are organized into [`Aespa-Lib`](./include/Aespa-Lib/), [`Pas1-Lib`](./include/Pas1-Lib/), [`Sensors`](./include/Sensors/), [`Utilities`](./include/Utilities/), and [`Gfx-Lib`](./include/Gfx-Lib/).

[Cosmetics](./include/Cosmetics/) related things are organized into the categories [`Graphics`](./include/Cosmetics/Graphics/), [`LedLight`](./include/Cosmetics/LedLight/), [`Simulation`](./include/Cosmetics/Simulation/), and [`Videos`](./include/Cosmetics/Videos/).


# Extra


## Resources

some tools that to be used for my robot's development.

- [VEX Path Planner (Scratch tool)](https://scratch.mit.edu/projects/921506148/) for path planning and autonomous
- [Image Array (Web tool)](https://mariochao.github.io/image-array/) for converting images to arrays for drawing
- [CyberChef](https://gchq.github.io/CyberChef/) for mirroring autonomous routes


## Other Programs

other helpful repos:

- [Vex Library Test](https://github.com/MarioChao/Vex-Library-Test) - code written in C++11 that can be tested locally (**without** V5 Brain):
	- Aespa Library - geometry, utilities, & units
	- Pas1 Library - splines & 2d motion profiles
- [vex video display](https://github.com/MarioChao/vex-video-display) - basic program for displaying multiple videos on V5 Brain (**without** SD card)
- [LemLib](https://github.com/LemLib/LemLib) - comprehensive PROS template that inspired part of this repository
- [WPILib (allwpilib)](https://github.com/wpilibsuite/allwpilib) - FRC software library that also greatly inspired us
