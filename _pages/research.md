---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

{% include base_path %}

Manufacturing systems face continuous variability. Product specifications change from order to order, material properties vary between batches, machines drift from their nominal models, and production schedules change within hours. My group develops learning-based control, optimization, and scheduling methods that adapt to these changes from operational data and keep the physical system within its safety constraints with high probability.

The work follows three research lines, and we test the methods on hardware in our lab and with our partners. A [recent research overview (PDF)](/files/AR_research.pdf) summarises the work.

## [Safe and sample-efficient controller tuning and adaptation](/research/safe-adaptive-control/)

Precision manufacturing equipment needs well-tuned controllers, and the tuning has to be repeated when the dynamics drift or differ between machines. We combine safe Bayesian optimization, meta-learning, and reinforcement learning with model-based methods such as MPC and iterative learning control. Digital twins of different fidelity supply prior information, so controllers adapt on the real machine from few experiments while the constraints hold with high probability.

<p align="center"><img src="/research/goose.png" alt="Safe Bayesian optimization for controller tuning" style="max-width: 70%; margin: 1em 0;"></p>

## [Learning-based control for robotic manufacturing](/research/industrial-robotics/)

Robotic manufacturing tasks change from part to part, and some involve materials that deform. We develop control of deformable objects based on differentiable simulation, iterative learning control for vibration suppression in delta robots, optimization-based path planning for fibre winding and robotic 3D printing, and residual reinforcement learning for visual servoing with transfer from simulation to the real robot.

<p align="center"><img src="/research/x2.png" alt="Robotic manipulation in simulation and on the real robot" style="max-width: 70%; margin: 1em 0;"></p>

## [Adaptive planning and process control](/research/planning-and-process-control/)

On the process level, we tune in-situ feedback controllers for laser powder bed fusion with Bayesian optimization, to limit overheating in critical part geometries. On the production level, we develop deep reinforcement learning for flexible job-shop scheduling with random job arrivals. In building control, we compare reinforcement learning and MPC with comfort treated as a constraint or as a cost.

<p align="center"><img src="/research/planning.png" alt="Job-shop schedule with a newly arriving job" style="max-width: 70%; margin: 1em 0;"></p>

## Learning Robotics Lab

The lab at the ZHAW Centre for Artificial Intelligence in Winterthur houses a robotic fibre-winding cell, the R3PT robotic 3D-printing system, collaborative robots from Universal Robots and FANUC, and an AGV. Our earlier experiments on laser powder bed fusion and precision motion systems ran on equipment at ETH Zurich and inspire AG.

## Projects

- Robotic 3D printing (R3PT), SNSF and Innosuisse Bridge Discovery, with the Automatic Control Laboratory at ETH Zurich and inspire AG
- NCCR Automation (SNSF): projects on safe learning and control, and chair of the Startup and Entrepreneurship Task Force
- DMaaST (Horizon Europe): dynamic production scheduling with European partners
