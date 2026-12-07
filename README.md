# HAPI AIaD

**Human-Authorized Physical Interaction for AI-assisted Development**

HAPI is a robotic test station I'm developing to help AI coding agents interact with physical devices. I want to be able to test smartphones, smart glasses and robotic systems remotely, without having to be physically present for every interaction.

The station combines the movement system of an existing 3D printer with interchangeable tools and adjustable device holders. My goal is to control the station manually, let agents perform routine tests and approve individual physical actions remotely when my input is needed.

![HAPI AIaD laboratory test station concept](docs/evidence/hapi-test-station.webp)

*Concept render of the proposed test station.*

## Current development

![HAPI AIaD motion control dashboard](docs/evidence/hapi-desktop.webp)

*HAPI control interface in simulation mode.*

The initial motion and control platform is operational, using a Creality Ender 3 V2, its original controller and a Raspberry Pi 3 B+.

The current prototype includes:

- Remote control of the X, Y and Z axes.
- A dedicated control interface inspired by Fluidd.
- Manual positioning, movement increments and speed controls.
- Camera monitoring.
- An API for coding agents.
- Separate operator and agent control sessions.
- Movement limits, stop controls and activity logging.
- Simulation and live hardware connection modes.

The original printer hardware and printing functionality are preserved.

## Hardware design

I'm using the Ender 3 V2 as the mechanical platform. Its existing axes provide the main positioning, while a new modular toolhead will handle physical interactions.

For the [element14 Rise of the Robots challenge](https://community.element14.com/challenges-projects/design-challenges/rise-of-the-robots/dc/dc/92/rise-of-the-robots-robotics-design-challenge), I plan to develop the interaction tools around the NXP FRDM-MCXA156. The board will control the new mechanisms, read sensor feedback and coordinate individual physical actions.

The NEMA 11 stepper motors and continuous-rotation microservos supplied with the kit can be used for fine positioning and button operation. I'll select the actuators and sensors according to the needs of each tool.

Adjustable 3D-printed fixtures will accommodate different device sizes and button locations.

## System architecture

![HAPI AIaD high-level system architecture](docs/architecture/hapi-system-architecture.webp)

*Planned system architecture, including the NXP-controlled interaction tools and future extensions.*

## Roadmap

### Stage 0 — Motion platform and HAPI interface

The initial motion and control platform is implemented. The following six stages cover the development planned for the Rise of the Robots challenge.

| Stage | Objective |
| --- | --- |
| 1 — Research and integration design | Evaluate the sponsored components and define the electrical and mechanical design. |
| 2 — Embedded development | Develop the NXP firmware, communication, actuator control and sensor feedback. |
| 3 — Mechanical design and manufacturing | Design and build the modular toolhead, adjustable smartphone fixture and button actuators. |
| 4 — System integration | Connect the NXP-controlled tools to the existing HAPI application and motion platform. |
| 5 — Application testing | Test repeatable touchscreen interactions, physical button operation, remote observation and human-authorized actions. |
| 6 — Documentation and final demonstration | Publish progress updates, designs, implementation details, test results and a final demonstration. |

## Future Extensions

After the initial smartphone workstation, I plan to explore interchangeable smart-glasses fixtures, electronic device testing and supervised testing of small robotic mechanisms. These are future applications of HAPI, outside the initial challenge scope.

## Project documentation

- [Architecture](docs/architecture/)
- [Design decisions](docs/decisions/)
- [Tests](docs/tests/)
- [Project gallery](docs/evidence/)

[My portfolio](https://ricardobraga.com)
