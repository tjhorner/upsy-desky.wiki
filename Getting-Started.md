This page will guide you through setting up your new Upsy Desky with your home automation system and your standing desk. It should take 5-10 minutes, but probably less.

# Step 1: Flash the Firmware

> TL;DR: Flash the firmware [here](https://shop.horner.tj/things/upsy-desky/setup/stock).

Your Upsy Desky does not come with firmware flashed, so you will need to do it yourself. There are a few different ways to do this, but we'll go over the quickest.

The stock firmware is an ESPHome config with many useful components like a captive portal, native API, and the standing desk component. If you have Chrome (or a Chromium-based browser) you can flash the stock firmware directly from the web. Otherwise, you will need to download the binary yourself and flash using something like Tasmotizer or esptool.

Whichever method you choose, you'll need to connect a USB-C cable from your computer to the Upsy Desky, then flash it.

[Flash Stock Firmware](https://shop.horner.tj/things/upsy-desky/setup/stock)

# Step 2: Connect to Wi-Fi

> TL;DR: Connect to the `upsy-desky-XXXXXX` network (password: `hunter2hunter2`), enter Wi-Fi credentials in captive portal prompt.

If you flashed via the web, you can configure your Wi-Fi details from the same page after flashing. Otherwise, follow the steps below.

Once the stock firmware is flashed and your Upsy Desky is plugged into power (via USB-C), you should see a Wi-Fi network starting with `upsy-desky` nearby. Connect to it with your phone or laptop (the password is `hunter2hunter2`); the captive portal page should automatically appear but if it doesn't, you can go to `http://192.168.4.1` in your browser. If it still doesn't appear, make sure you are connected to the Upsy Desky's network.

Follow the instructions on this page to connect it to your Wi-Fi network.

# Step 3: Connect to Home Assistant

> TL;DR: Home Assistant will ask to add the device. Do that.

Once connected to your network, Home Assistant should automatically pick the device up and offer to add it. If it doesn't, make sure it's properly connected to Wi-Fi. Check your router's settings to get its IP and add an ESPHome integration to Home Assistant manually, if you need to.

If you don't use Home Assistant, you can still control your desk from the built-in web UI by navigating to its IP address or hostname in your browser. ESPHome also offers support for several common protocols such as [MQTT](https://esphome.io/components/mqtt.html), so you can use it with any system that supports those. Check [the ESPHome documentation](https://esphome.io/#core-components) for more information on what it supports. (TIL it supports CAN bus? lol)

# Step 4: Configure

> TL;DR: See [[Configuration]].

Once connected to Home Assistant, you can see the configuration options in the Home Assistant frontend and tailor them to your needs. See [[Configuration]] for details on what each option does. You will likely need to change them for your specific desk.

# Step 5: Connect to Desk

> TL;DR: Plug one RJ45 jack into the control box, and the other into the keypad. Doesn't matter which one is which. Test to see if it works in Home Assistant.

Once your Upsy Desky has been integrated with Home Assistant, you can unplug the USB-C cable — the desk itself will provide power. Connect your Upsy Desky to your desk's control box using an RJ45 cable (it doesn't matter which jack you use), then after a minute or so check Home Assistant to see if you are able to control it properly. At this point you can also optionally connect the stock keypad to the open RJ45 jack on the Upsy Desky so you can use that as well.

If you are having trouble with any of these steps, see [[Troubleshooting]].

# Step 6: Print Enclosure (if you need to)

If you didn't order a 3D-printed enclosure with your Upsy Desky, you can print your own. If you ordered from my Tindie shop, I have included the necessary mounting hardware for the PCB, but if you didn't, you will need:

- 2 M3x4mm machine screws
- 1 M2x4mm machine screw

The necessary STL files are available from this GitHub repo, under [the enclosure directory](https://github.com/tjhorner/upsy-desky/tree/master/enclosure). Once printed, place the PCB in the case (it's a tight fit), screw it in, then snap the top on.

At this point you can finalize the installation by sticking the Upsy Desky on the underside of your desk using the provided mounting adhesive (if you purchased an enclosure).