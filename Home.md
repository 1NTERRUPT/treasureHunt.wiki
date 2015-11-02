# Welcome to the Treasure Hunt Wiki! #

## Purpose ##

The treasure hunt is like a CTF, but not really a CTF. The idea is to create environments that mirror real-world environments including common mistakes that humans make. Our belief is that security is far more about the humans than about technology and catching the mistakes that people make will help our participants be more reflective of their own security (bad) habits.

## Introduction of Industrial Control Systems (ICS) ##
Industrial control systems are what power, run, and monitor critical infrastructure networks (or just control networks) such oil refineries, manufacturing plants, pharmaceutical manufacturing, and so on. Due to a number complicating factors, ICS are particularly vulnerable to malicious attacks as well as human error, and a different approach to security needs to be taken with these systems.

We are introducing ICS concepts into the treasure hunt starting with the Worcester 2016.1 event in order to build familiarity with the concepts and techniques in securing control networks. ICS security is an area where IT security and the industrial operations technology (OT) groups have a hard time understanding the others' culture and motivations. By introducing our participants to security in ICS environments, the existing IT/OT culture gap will be non-existent because they will have started with these concepts already in mind.

### The Purdue Model: Overview ###
The Purdue Model (see diagram below) is a reference model used to describe industrial networks at a high level. In short, there are five levels:
- Levels 4 and 5 represent the corporate network, which is also referred to as the IT network;
- A DMZ sits between Levels 4 and 3;
- Level 3 consists of higher level infrastructure systems, which can include common IT systems such as directory servers, although they may be independent of their corporate counterparts;
- Level 2 consists of systems such as human-machine interface (HMI) applications and supervisory control and data acquisition (SCADA) systems that aggregate lower level inputs for monitoring, reporting, and decision-making purposes;
- Level 1 devices will include process logic controllers (PLCs), remote terminal units (RTUs), and other similar devices that operate Level 0 devices and feed data up to Level 2;
- Level 0 are the devices such as actuators, sensors, and so on that perform tasks and report to Level 1.

### The Purdue Model: Sample Diagram ###
![Purdue Model diagram] (http://www.cisco.com/c/dam/en/us/td/i/200001-300000/220001-230000/227001-228000/227643.eps/_jcr_content/renditions/227643.jpg)

## The Role of Model in the Treasure Hunt ##
The "industrial" environments that we will be build into the treasure hunt will follow the Purdue Model. In general, there will be a corporate network with WiFi, a file server, workstations, and other similar devices to represent a corporate network. There will be a DMZ under which there will be a Level 3 file server (and other devices), Raspberry Pis to represent HMI systems at Level 2, Arduinos and other hardware controllers at Level 1, and motors, pumps, sensors, etc. at Level 0.

## How Are Points Assigned? ##
We don't score during the Treasure Hunt - at least, not at this point. These networks will contain enough real-world vulnerabilities and problems that it's doubtful anyone will get through them all in the time allotted, but getting through them all isn't the point. The point is to understand how the people our participants may some day be responsible for protecting make mistakes and behave in ways that put their environments at risk. Understanding the human element and knowing how to mitigate those risks will put them in a better place to defend their environments.