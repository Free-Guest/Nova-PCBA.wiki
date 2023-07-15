Welcome to the Nova-PCBA wiki!

Guidance and navigation control/attitude determination and control Subsystem Sensor PCBA for a small CubeSat based design. 

https://pressbooks-dev.oer.hawaii.edu/epet302/chapter/7-5/

# Schedule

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

![11_08-Magellan-SF-Func-Block600x631](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/92d55b54-c700-4816-a182-dcb865c30687)

In general, a typical spacecraft is made of several common subsystems that function together for the spacecraft to perform it's mission. 

### Structure Subsystem

The structure subsystem provides the overall mechanical structure for the spacecraft. It ensures all components are supported and that it can withstand handling and load stresses due to space slight. 

### Data Handling and Command Subsystem

![Screen Shot 2023-06-21 at 9 39 08 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/d7a6a3ff-9683-4650-a403-a74fd823f96e)

The central processing unit responsible for the overall management of the spacecraft's systems. It manages all the onboard commands and sensory input. It does this by processing and storing data from all the various subsystems and issues commands to other systems. Usually this is the highest compute device onboard the spacecraft and the most critical in terms of operation. This cpu is usually comprised of several compute cores, dsp cores, graphics cores, etc capable of processing instructions in parallel between the cores. Its clock runs in the GHz and has mass storage for volatile and non volatile memory. It is able to interface between the different subsystems through a combination of high speed and low speed data busses, depending on the system and interface. 

In summary, the data handling and command system is responsible for:
* Ingesting data from the payload.
* storing payload data and spacecraft state of health data.
* managing or coordinating the passing of data through the software pipeline.
     * This action may require on-board time synchronization.
* receiving data from the receiver and passing data to the transmitter.
* executing user commands and transition between user-dictated modes of operations (event sequencing).
* monitoring health and performances of all subsystems.
* handling mode transitions without user intervention.
* detecting, isolating, and recovering from spacecraft failures, commonly reverting to a safe mode

### Power Subsystem

![Screen Shot 2023-06-21 at 9 00 29 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/779717f3-d4c7-4534-8081-4d1ea16f28f2)

The power subsystem has 3 main jobs. It needs to generate, store, and distribute power throughout the spacecraft. Power generation is usually high voltage DC. Depending on the size of the spacecraft, this DC voltage can be inverted to an AC voltage for power transmission through out the spacecraft. In general, this power is generated through solar panel arrays, and then regulated using DC to DC converters, then stored using LIPO batteries for power when the spacecraft is not in proximity of the sun. Whichever power source is currently in use, this DC voltage is distributed to the various loads aboard the spacecraft. 

In summary, the power subsystem is responsible for: 

* Generating power for the spacecraft
* Storing energy to power the spacecraft
* Managing the power distribution to spacecraft subsystems
* Voltage conversion and point of load applications to distributed spacecraft components

### Telecommunications Subsystem

![j4f1EKY8](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/9e1c2d86-9b73-4af9-817a-8cbc8d60fa9c)

![Screen Shot 2023-06-21 at 9 20 03 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/beeaf256-c1c5-4282-91dd-daf2f6c170b8)

The telemetry or communications subsystem is responsible for maintaining the communication link between the spacecraft and the ground. This is done through high power RF transceivers and antenna arrays. 

In summary, the communications subsystem is responsible for: 

* Sending payload data to the ground based on the mission requirements
* Sending spacecraft diagnostics data to the ground
* Receiving commands from the ground for operations

### Thermal Management System

The thermal management system manages the temperatures of the components of the spacecraft. It uses the fundamentals of thermodynamics to regulate heat transfer of different components to keep them in safe operating ranges. 

Since spacecraft operate in extreme temperature environments that change rapidly from one extreme to the other, the TMS system uses temperature systems to monitor component temperatures. There are both passive and active thermal controls. 

In summary, the thermal management system is responsible for:

* Maintaining spacecraft component thermals within a required range
* Controlling the spacecraft thermal environment
* Interfacing with temperature sensors to monitor temperatures
* Reject heat in space or absorb it as necessary

### Attitude Determination and Control System

![Screen Shot 2023-06-21 at 9 31 39 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/4f44a0eb-49b8-4e4e-a970-9227673e1f8e)

The ADCS is responsible for sensing the direction, speed, orientation, determining the attitude and controlling it to a desired position based on the sensor feedback. This system is responsible for the hardware and software algorithms that estimate and control the spacecraft’s orientation.

![Screen Shot 2023-06-21 at 9 34 23 PM](https://github.com/Free-Guest/Nova-PCBA/assets/98558742/8e28e81a-9afc-4c52-bfbd-b13b557f0536)

In summary, the ADCS system is responsible for:

* Sensing external cues from the environment that could resolve an attitude or orientation
* Sensor fusion of measurements into an attitude determination algorithm that resolves attitude
* Controlling the spacecraft’s attitude by sending control algorithm commands to actuators
* Pointing, tracking, and/or slewing along a trajectory with a level of precision and accuracy defined by the needs of the payload or mission

### Propulsion Subsystem

This system is responsible for controlling the thrusters of the spacecraft. Based on commands sent to this system from the flight computer and sensor feedback, a controlled output can be sent to the motors to issue this command. This is an area where FPGAs can be used to accelerate the command and data processing and issuing realtime commands to the thrusters and actuators. 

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

Loose or N/A due to it being a prototype.

Cost under $200 dollars for a board, components, and all sensors

PCIE/104 form factor design

All components both IC and passives shall be qualified from -55C to +125C

Li-Ion batteries must be -20C to +40C

The PCBA shall be designed with COTS parts 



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
