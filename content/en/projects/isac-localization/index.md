---
title: Radio-Based Localization and ISAC for Autonomous Systems
date: 2025-04-01
summary: >
  Using the wireless signals that robots already exchange, from Wi-Fi to next-generation
  cellular networks, as a sensor for localization, and combining them with LiDAR and IMU in
  SLAM. Part of a broader interest in Integrated Sensing and Communication (ISAC).
tags:
  - ISAC
  - SLAM
  - 6G
  - Signal Processing
  - Wireless Sensing
links:
  - type: site
    url: https://tr.is.tohoku.ac.jp/
    name: Tough Robotics Lab
---

## Overview

Robots, vehicles and drones are constantly sending and receiving radio signals to stay
connected. Those signals are also shaped by the space they travel through: their delay, phase
and frequency shift carry information about distance, direction and motion. The idea behind
**Integrated Sensing and Communication (ISAC)** is to treat communication and sensing as one
problem, so that the wireless link a robot already has can also tell it where it is.

I approach this from the robotics side. Rather than designing new networks, I ask how much
useful information can be drawn from the signals that are already available, and how to combine
it with the sensors robots already carry, such as LiDAR and IMUs, to make localization more
robust.

## Why Radio?

Cameras and LiDAR are excellent sensors, but they share some weaknesses. They need a clear line
of sight, they suffer in darkness, smoke and dust, and they struggle in long corridors or open
spaces where the geometry repeats itself. Radio behaves differently: it does not depend on
lighting or texture, and the position of a transmitter gives an absolute reference that does
not drift over time.

6G and Beyond 5G networks will make this even more attractive. Wider bandwidths at higher
frequencies give finer range resolution, large antenna arrays make it possible to measure the
direction a signal arrives from, and denser deployments mean a robot will usually be within
reach of several access points at once.

## Research Topics

### Getting Usable Measurements out of Wi-Fi

Commodity Wi-Fi hardware reports channel state information (CSI), but its phase is corrupted by
hardware offsets that rotate it from packet to packet. I work on correcting this phase rotation
with the MUSIC algorithm, so that CSI can be used as a reliable measurement for sensing.

### Velocity from Doppler Shift

When a robot moves, the frequency of the signal it receives shifts slightly. I have been
estimating velocity from this Doppler shift, first with a software-defined radio (SDR) and then
with ordinary Wi-Fi signals, as a measurement that complements wheel odometry and inertial
sensing.

### Tightly Coupling Radio with LiDAR-IMU SLAM

On their own, radio measurements are noisy and affected by multipath and non-line-of-sight
propagation. Instead of fusing a radio-only position estimate after the fact, I feed the raw
radio observations into a factor-graph-based LiDAR-IMU SLAM alongside the other sensors, so that
each modality can correct the others where it is strongest.

### Wi-Fi as a General-Purpose Sensor

At NICT, I am extending this line of work toward using Wi-Fi signals more broadly as a sensor.

## Affiliation

Conducted at the [Tough Robotics Laboratory](https://tr.is.tohoku.ac.jp/), Graduate School of
Information Sciences, Tohoku University. Parts of this work were carried out as a research
assistant at AIST and NICT.
