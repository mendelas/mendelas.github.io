---
title: Robot Localization and Navigation
date: 2024-04-01
summary: >
  Localization and navigation for mobile robots in places where the usual cues are scarce,
  such as open, unstructured terrain where one stretch of ground looks much like the next.
tags:
  - SLAM
  - Localization
  - Navigation
  - Sensor Fusion
links:
  - type: site
    url: https://astro2.mech.tohoku.ac.jp/research/
    name: Space Robotics Lab
---

## Overview

A mobile robot has to know where it is before it can decide where to go. Most localization
methods get that answer by matching what a camera or LiDAR sees against distinctive structure
in the surroundings: corners, edges, textured surfaces. This works well inside buildings and on
city streets, but it breaks down quickly on open, unstructured ground, where the scenery is
monotonous and there is little for the sensors to lock onto.

In this project I worked on localization and navigation for exactly those situations: how to
keep a reliable estimate of a robot's position and orientation when the environment offers very
few features, and how to move safely on the basis of that estimate.

## Research Topics

### Localization with Few Features

When a scan or an image carries little information, the estimate has to lean on other sources.
I combined wheel odometry, inertial measurements and other onboard sensing so that each sensor
covers for the weaknesses of the others, and paid attention to how the estimate degrades when
one of them stops being informative, rather than assuming that every sensor is always reliable.

### Radio Signals as an Extra Cue

Radio signals provide position information that does not depend on what the surroundings look
like. I studied how angle-of-arrival (AoA) measurements can be combined with GNSS observations,
designing the AoA constraints and the GNSS observation weights together so that each source is
trusted to the right degree.

### Navigation on Unstructured Terrain

Driving safely on rough ground means judging from onboard sensing which areas are passable,
taking slope, roughness and obstacles into account. The aim is a robot that plans its own route
to a goal while avoiding risky areas, instead of relying on an operator to steer it step by step.

### Correcting Drift over Long Distances

On long runs, small dead-reckoning errors add up. Recognizing a place the robot has visited
before (loop closure) is the usual way to correct this drift, but appearance-based place
recognition struggles when everything looks alike. I looked at approaches that rely on geometry
and probabilistic reasoning rather than on appearance alone.

## Affiliation

Conducted during my master's program at the [Space Robotics Laboratory](https://astro2.mech.tohoku.ac.jp/),
Department of Aerospace Engineering, Tohoku University.
