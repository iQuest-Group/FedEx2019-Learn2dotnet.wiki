Welcome to the FedEx2019-Learn2dotnet wiki!

# The Original Intention

We intended to create an application that can be used in the Remote Learning program.

The application, once created, can be stripped of some implementations so that the students are required to add them back.

# Requirements

We will develop a Hub application that can manage some other Devices from the house (sensors, alarms, smart light bulbs, smart lockers, etc.
Te Hub must have a functionality to discover the devices and register them in its internal collection. The Hub can send actions to any device. These actions can be manually input by the user in an interface or can be sent as a reaction of some events.
Each device can send events to the Hub. For example a sensor will send an event when it detected a movement.

# Implementation Ideas

We will create a WPF application that will emulate devices. It will be able to create new devices, manually send events for a device.

The Hub will have a WPF interface. We can later request the students to replace it with a REST service that can be use by a Web interface (provided by us).