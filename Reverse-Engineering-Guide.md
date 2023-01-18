If your desk is not officially supported, or if you are having issues with functionality like getting or setting desk height, presets, etc. and have followed the [[Troubleshooting]] steps, then it is very possible that your desk uses a protocol that the firmware does not yet understand.

The protocols for standing desk control boxes are not usually published by their manufacturer, so we have to reverse engineer the communication between the keypad and control box as a man in the middle. Luckily, the hardware for the Upsy Desky is well-suited for this, since we have GPIO on both the RX and TX lines for the control box. No additional debugging hardware required!

This guide will go over the basic steps required in order to first capture the messages between the control box and keypad, then analyze them to create a decoder implementation in the ESPHome component that powers the firmware. I will use the Uplift v2 as an example throughout the guide, since that's the standing desk I have.

# Capturing Messages

## Flashing Firmware

Most standing desks communicate with UART, so I've compiled a special firmware with all the necessary ESPHome components to log all the RX/TX messages to the console for further analysis. The ESPHome config file roughly looks like this:

TK

# Analyzing Messages

TK