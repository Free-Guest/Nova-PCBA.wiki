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

### Sensors
Radiation effects are more prevalent depending on the orientation of the spacecraft. This needs a orientation and rad sensor to prevent this from happening.

## Unique Challenges for Space Avionics designs

Space avionics has several unique design challenges that make design and testing these designs more rigorous. Space electronics need to be extremely reliable as once they are launched in space, there is not the option for a technician or engineer to rework or update the design. They must be able to operate autonomously for years in very extreme environments. 

Space avionics will experience extreme temperature variations consistently and must be resilient to extreme hot and cold temperatures. 

There is no way to dissipate heat except through radiation storms which is a challenge for thermal controls on space pcbs. 

### Radiation 

Radiation is the transmission of energy in the form of waves or particles through a physical medium or free space. 

Sources of radiation are generated from within and beyond our current solar system. This harmful phenomena can cause degradation that leads to the failure of electrical components and systems in spacecraft and satellites. 

Since radiation is ever present, this makes electrical design a challenge to deal with the aggressive effects that radiation can cause to designs.

A couple of examples of the effects of radiation to spacecraft avionics:

* Performance degradation of components due to trapped charge caused by Total ionization
* Single Event Transient (SET)
* Single Event Upset (SEU) - Bit flips
* Single Event Latch up - Will only be corrected after a power cycle
* 

Several protections can be incorporated into the design to help protect against radiation effects. This includes software optimization, redundancy, rad hardened part selection for critical components such as processors, and thorough testing of designs to ensure working operation.

Analysis tools for radiation environments are available from NASA,ESA

### Thermals

### Vacuum

Space is a vacuum meaning there is no matter air being one of them, or an extremely low pressure environment. As a result, outgassing/degassing is a critical issue for designs due to the low pressure vacuum. 

Outgassing will cloud the lenses of sensitive optical equipment or cause severe damage to electrolytic capacitors. 

### Power 

Power is limited by being in space and having to rely on a combination of battery and solar arrays for power


### Weight
Weight is a consideration as more mass added to the spacecraft drives cost up significantly


### Vibration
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
