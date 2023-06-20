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

## Orbits
![Screen Shot 2023-06-20 at 12 11 28 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/c9edf073-a8dc-4cef-9ac3-8b1a4ec28ee4)

Low Earth Orbit or LEO is classified as as an orbit that is close to the earths surface ranging anywhere between 160 km to 1000 km above the earth's surface. In comparison, most commercial airliners do not fly in altitudes more than 14 km 


![](https://www.esa.int/var/esa/storage/images/esa_multimedia/images/2020/03/low_earth_orbit/21862713-4-eng-GB/Low_Earth_orbit_pillars.png)

Common applications for LEO are satellite imaging, human space flight, and telecommunications. A special consideration for communications satellites is since the time to orbit the earth is approximately 90 minutes, there would need to be a constellation or large coverage of satellites so that they can maintain proper communication with the ground based systems. 

## Unique Challenges for Space Avionics designs

Space avionics has several unique design challenges that make design and testing these designs more rigorous. Space electronics need to be extremely reliable as once they are launched in space, there is not the option for a technician or engineer to rework or update the design. They must be able to operate autonomously for years in very extreme environments. 

Space avionics will experience extreme temperature variations consistently and must be resilient to extreme hot and cold temperatures. 

There is no way to dissipate heat except through radiation storms which is a challenge for thermal controls on space pcbs. 

## Overview of Spacecraft Avionics Systems

## Board System Design

For the Attitude Determination and Control sub system, it is split into a backplane and plug in cards for functionality. The backplane is the comm and power delivery system, connected to the spacecraft main power and data busses (thinking ethernet or POE maybe). The plug in cards will be connected using either simple wiring (rs232, rs424, or pcie) depending on speed, data, hardware/software complexity, and cost requirements. 

Focus on commercial off the shelf parts or COTS instead of mil spec/aerospace spec components for cost and schedule reduction. 

### Sensors
Radiation effects are more prevalent depending on the orientation of the spacecraft. This needs a orientation and rad sensor to prevent this from happening.

### Radiation 

![gLvBQSC4](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/d208b0f7-7448-4c8c-8cef-509fa8f07e56)

Radiation is the transmission of energy in the form of waves or particles through a physical medium or free space. 

Sources of radiation are generated from within and beyond our current solar system. This harmful phenomena can cause degradation that leads to the failure of electrical components and systems in spacecraft and satellites. 

Since radiation is ever present, this makes electrical design a challenge to deal with the aggressive effects that radiation can cause to designs.

A significant radiation has on the effect in space electronics is Single Event Effects which can induce soft errors or more detrimental hard errors.

Single Event Effects are when high energy particles penetrate the spacecraft's surface and disrupts electronic equipment. This results electrical transient that disrupts the device.

Single Event Effects can be either a hard error or a soft error.

Soft Errors are errors where the damage is temporary and non-destructive. These include:

* Single Event Upset (SEU) - A change of state or transient induced by an ionizing particle impacting a device. These are soft bit errors that a power cycle or reset of the device can normally fix. This can be detected by triplicate redundancy and a voting system to detect bit errors as well traditional error correction codes (ECC).

* Single Event Latchup (SEL) - A destructive condition where the component draws excessive current that causes a short to ground. This large current transient can exceed the device's maximum maximum limitations. This can be recovered by a power cycle.

Hard Errors are errors where damage is permanent. This includes:

* Single Hard Error - An SEU that causes a permeant state change such as a stuck bit in a memory device.

* Single Event Burnout - Non reversible device failure due to a high current state in a power transistor.

* Single Event Gate Rupture - A destructive rupture of a gate insulator. 

Single Event Errors can be mitigated by 

Several protections can be incorporated into the design to help protect against radiation effects. This includes software optimization, redundancy, rad hardened part selection for critical components such as processors, and thorough testing of designs to ensure working operation, shielding, watchdog timers, Error Detection and Correction.

Analysis tools for radiation environments are available from NASA,ESA

### Thermals

Space craft avionics will undergo significant temperature variations while in orbit. This means components and pcbs materials will need to be carefully selected so that they withstand these temperature ranges. 

Since space is a vacuum, spaceships incorporate a thermal management system which helps dissipate heat that is built up in the vessel. 

### Vacuum

Space is a vacuum meaning there is no matter air being one of them, or an extremely low pressure environment. As a result, there a several important disadvantages and advantages for spacecraft electronics.

Disadvantages:
1. Out-gassing: Caused by gas bubbles that are normally trapped under atmospherioc pressure are released in the Vacuum. Out-gassing will cloud the lenses of sensitive optical equipment or cause severe damage to electrolytic capacitors. 

2. Heat Transfer: No conduction or convection, only radiation. This means that avionics will only be able to mediate thermal energy and need specialized thermal managment system to handle this.

Advantages:
1. RF Signal Attenuation: Radio-frequency signals do not suffer attenuation in a vacuum like they do under atmospheric pressure. 

### Power 

Power is a limited commodity and most electronics designs need to be designed for low power situations. Spacecraft rely on a combination of battery and solar arrays for power

### Weight
Weight is a important consideration as more mass added to the spacecraft drives cost up significantly for fuel

### Vibration
Avionics components will see significant vibrational forces during launches and reentry. G forces can be upwards of 30g

### Redundancy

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
