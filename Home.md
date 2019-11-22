Welcome to the FedEx2019-Learn2dotnet wiki!

# The Original Intention

We intended to create an application that can be used in the Remote Learning program.

The application, once created, can be stripped of some implementations so that the students are required to add them back.

# The requirements

We will develop a Hub application that can manage some other Devices from the house (sensors, alarms, smart light bulbs, smart lockers, etc.
Te Hub must have a functionality to discover the devices and register them in its internal collection. The Hub can send actions to any device. These actions can be manually input by the user in an interface or can be sent as a reaction of some events.
Each device can send events to the Hub. For example a sensor will send an event when it detected a movement.