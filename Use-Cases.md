# Hub Application
## Pairing a device with the Hub
    * actor - hub
    * action - send ping
    * steps - add in devices list all devices the responded to the ping
## Unpairing a device
    * actor - admin
    * action - selects device delete command
    * steps - remove device from the list
## Device goes On
    * Actor - device
    * action - announces the hub
    * steps
        * sets state of the device to on
        * get devices version and type
        * update firmware if necessary
## Device goes Off
    * Actor - device
    * action - announces the hub
    * steps - sets state of the device to off
## Device monitoring
    * actor - hub
    * action - ping each device
    * steps - update each device status
## Upload new device firmware
    * actor - admin
    * action - upload a new firmware
    * steps
        * store the firmware
        * get devices version and type
        * send firmware to devices if necessary
## send manual action to a device
## device sends event to hub
## create scenario (event -> action)

# Devices Application
* Create a new device
* Delete a device
* Turn On
* Turn Off
* Send event
* Action received
* Firmware update received
* Turn Pairing mode on