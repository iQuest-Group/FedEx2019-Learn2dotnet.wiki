# Hub Application
* Pairing a device with the Hub
    * actor - hub
    * action - send ping
    * steps - add in devices list all devices the responded to the ping
* Unpairing a device
    * actor - admin
    * action - selects device delete command
    * steps - remove device from the list
* Device goes On
    * Actor - device
    * action - announces the huh
    * steps - sets state of the device to on
* Device goes Off
    * Actor - device
    * action - announces the huh
    * steps - sets state of the device to off
* Device monitoring
    * actor - hub
    * action - ping each device
    * steps - update each device status
* 

# Devices Application
* Create a new device