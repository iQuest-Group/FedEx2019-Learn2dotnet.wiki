# General Use Cases

## Create a new device
## Delete a device

# Per Device Use Cases

## Turn Pairing mode on (for a Device)
* Actor: User
* Action: Clicks the Pairing button
* Steps:
    * Start a TCP Listener
    * Receive ping from HUB
    * Stop the TCP Listener
    * Sends pong to HUB
    * Receive Hub Info (ip + port of the Hub's listener)
    * Store Hub Info
    * Connect to Hub (ip + port received from Hub)

## Turn On
* Actor: User
* Action: Clicks On button
* Steps:
    * Connect to Hub (Create TcpClient)

## Turn Off
* Actor: User
* Action: Clicks Off button
* Steps:
    * Disconnect from Hub (Close TcpClient)

## Send event
* Actor: User
* Action: Types an event text and clicks Send button
* Steps:
    * Sends the event text to Hub (using existing TcpClient)

## Action received
## Firmware update received