Welcome to the Nova-PCBA wiki!

Guidance and navigation control/attitude determination and control Subsystem Sensor PCBA

Schedule

Theory: 2023-06-15 to 2023-06-19

Requirements: 2023-06-19 to 2023-06-21

Architecture: 2023-06-22 to 2023-06-29

Design: 2023-07-01 to 2023-07-31

Testing: TBD

Firmware: TBD

# Theory 

## Overview of Spacecraft Avionics Systems

## Board System Design

For the Attitude Determination and Control sub system, it is split into a backplane and plug in cards for functionality. The backplane is the comm and power delivery system, connected to the spacecraft main power and data busses (thinking ethernet or POE maybe). The plug in cards will be connected using either simple wiring (rs232, rs424, or pcie) depending on speed, data, hardware/software complexity, and cost requirements. 

Focus on commercial off the shelf parts or COTS instead of mil spec/aerospace spec components for cost and schedule reduction. 

## Unique Challenges for Space Avionics designs

Space avionics has several unique design challenges that make design and testing these designs more rigorous. Space electronics need to be extremely reliable as once they are launched in space, there is not the option for a technician or engineer to rework or update the design. They must be able to operate autonomously for years in very extreme environments. 

Space avionics will experience extreme temperature variations consistently and must be resilient to extreme hot and cold temperatures. 

There is no way to dissipate heat except through radiation storms which is a challenge for thermal controls on space pcbs. 

Radiation 

Vacuum 

Bit flips from Singe Event Upsets

Solar Storms

Power is limited by being in space and having to rely on a combination of battery and solar arrays for power

Weight is a consideration as more mass added to the spacecraft drives cost up significantly

Vibration resistant, will see extreme vibrations upwards of 20g

## Redundancy

Utilizes triple redundancy by including 3 separate boards all with the same functionality. One is the active board and the 2 others are constantly checking the active board for proper operation. If a fault is detected, the system will send an alert to the command and data handling subsystem to handle the error.

# Requirements 

# Architecture 

## Block Diagram 

# Design

## Part Selection

### Power

### Processor

### Sensors

### ADC

### Input Protection

### Level Shifters

### I2C

## Schematic

### Schematic Review

## PCB 

### Stackup

### Rules 

### Placement

### Routing

### Review

### Manufacturing Documentation

# Testing - TBD

# Firmware - TBD
