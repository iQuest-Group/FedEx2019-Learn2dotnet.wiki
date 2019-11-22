# Hub Application
## Pairing a device with the Hub
* Actor: Admin
* Action: Clicks the pairing button.
* Steps:
    * Send a ping on all ports
    * Add in devices list all devices the responded to the ping
## Unpairing a device
* Actor: Admin
* Action: Clicks the delete button of a Device
* Steps
    * Remove device from the list
## Device goes On
* Actor: A device
* Action: Sends a message to the Hub on TCP
* Steps:
    * Set state of the device to on
    * Get devices version and type
    * Update firmware if necessary
## Device goes Off
* Actor - device
* Action - announces the hub
* Steps - sets state of the device to off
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