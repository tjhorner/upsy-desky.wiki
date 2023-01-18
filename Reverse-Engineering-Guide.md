> This guide is under construction.

If your desk is not officially supported, or if you are having issues with functionality like getting or setting desk height, presets, etc. and have followed the [[Troubleshooting]] steps, then it is very possible that your desk uses a protocol that the firmware does not yet understand.

The protocols for standing desk control boxes are not usually published by their manufacturer, so we have to reverse engineer the communication between the keypad and control box as a man in the middle. Luckily, the hardware for the Upsy Desky is well-suited for this, since we have GPIO on both the RX and TX lines for the control box. No additional debugging hardware required!

This guide will go over the basic steps required in order to first capture the messages between the control box and keypad, then analyze them to create a decoder implementation (this is the component which provides the current height) in the ESPHome component that powers the firmware. I will use the Uplift v2 as an example throughout the guide, since that's the standing desk I have.

# Capturing Messages

## Flashing Firmware

Most standing desks communicate with UART, so I've compiled a special firmware with all the necessary ESPHome components to log all the RX/TX messages to the console for further analysis. The ESPHome config file roughly looks like this:

TK

## Generating Captures

Now that we have a way to capture UART messages between the two devices, we need to perform actions that send the messages we want to analyze. Basically, you'll need to press the buttons on your keypad corresponding to the action you want to intercept or perform. Since we are building a decoder, we will want to analyze the messages from the control box which informs the keypad of the current height.

Once you have the Upsy Desky connected to both the control box and keypad, you will want to go to its web page by visiting the IP (or by viewing the ESPHome logs through the dashboard or CLI). Then raise your desk to its maximum height, then lower to the minimum height. This will give us a comprehensive capture of what the structure of the packet looks like, and what the range of heights can be.

On my Uplift v2 desk, here is what part of my ESPHome log looks like:

TK

# Analyzing Messages

Your capture may just look like a bunch of random hex numbers, but look close enough and we can see a pattern forming: the messages usually start and end the same way. We can group a sample of the packets based on this pattern and begin to determine the basic structure.

Here is a sample of messages that I have organized based on this method:

TK

Next, let's try to determine what each byte means, and where we can find the height in this message. If you've ever used an old video game trainer or Cheat Engine, then you should find yourself familiar with this process 😄

Let's try to find the height first. If we can reliably determine how the height is represented in each packet, we don't necessarily need to know what the other bytes mean and ignore them. The bytes we're looking for are rapidly changing from packet to packet, as well as either incrementing or decrementing in a near-linear fashion, since during our capture we were either lowering or raising the desk.

If we take a look at the first message and last message in my Uplift v2 capture, we can determine that the nth (TK) bytes represent the current height of the desk in the configured units (in my case, inches). Using this information, we can write a rudimentary decoder that just reads these messages and pulls the height from them.

TK