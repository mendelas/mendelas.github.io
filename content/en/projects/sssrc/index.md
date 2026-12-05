---
title: Small Satellite Development at Osaka Metropolitan University (SSSRC)
date: 2022-04-01
summary: >
  Development and operation of the small satellites OMUSAT-3 and Hirogari at the Space System
  and Space Science Research Center (SSSRC), Osaka Metropolitan University. I was responsible
  for the communications subsystem, from telemetry and telecommand to an SSTV mission that sent
  images of the Earth to amateur radio operators.
tags:
  - Satellite
  - Communications
  - SSTV
  - Amateur Radio
  - Embedded Systems
links:
  - type: site
    url: https://www.omu.ac.jp/eng/sssrc/
    name: SSSRC — Osaka Metropolitan University
---

## Overview

During my undergraduate years I was part of the satellite development team at the
**Space System and Space Science Research Center (SSSRC)**, Osaka Metropolitan University,
and worked on two small satellites, **OMUSAT-3** and **Hirogari**.
My main responsibility was the **communications subsystem**.

## Communications Subsystem

The communications subsystem is the satellite's only link to the ground, and I worked on each
of its main paths:

- **Telemetry (housekeeping):** sending the satellite's health data, such as power,
  temperature, attitude and the status of each subsystem, down to the ground station.
- **Telecommand (uplink):** getting commands from the ground station up to the satellite.
- **Mission data downlink:** delivering data from the mission payload to the ground reliably,
  within the link budget available on each pass.

Communications touches almost every other part of the satellite: power, the onboard computer
(OBC), attitude control and the payload. Doing the job well meant understanding the satellite
as a whole system, from power and thermal constraints down to packet framing and error
correction.

## SSTV Images for Amateur Radio Operators

For OMUSAT-3, I designed and implemented an **SSTV (Slow Scan Television)** transmission
mission. SSTV is a narrow-band image mode that amateur radio operators have used for decades:
the image is sent as an audio-frequency signal, so it can be decoded with an ordinary receiver
and a PC.

The goal was to transmit **images of the Earth taken from orbit** so that radio amateurs anywhere
in the world could receive them with their own equipment. I implemented the whole chain myself,
including modulation, color encoding, synchronization and timing, and fitted it to the
constraints of a spacecraft.

## Hirogari

I was also involved in **Hirogari**, another small satellite developed at SSSRC, and reported on
its operational status at a JSASS meeting. Working on two satellites at different stages gave me
experience across the mission lifecycle, from integration and testing before launch to operations
and troubleshooting in orbit.

## Affiliation

Developed at the [Space System and Space Science Research Center (SSSRC)](https://www.omu.ac.jp/eng/sssrc/),
Osaka Metropolitan University.
