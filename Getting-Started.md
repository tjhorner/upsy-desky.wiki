This page will guide you through setting up your new Upsy Desky with your home automation system and your standing desk. It should take 5-10 minutes, but probably less.

# Step 1: Flash the Firmware

The boards do not come with firmware flashed since some desks communicate differently, and you'll need the correct firmware for the desk you have. There are a few different ways to do this, but we'll go over the quickest.

Stock firmware binaries are provided for different desk brands — it's a pre-built ESPHome config with many useful components like a captive portal, native API, and the standing desk component already configured to your specific desk. If you have Chrome (or a Chromium-based browser) you can flash the stock firmware directly from the web. Otherwise, you will need to download the binary yourself and flash using something like Tasmotizer or esptool.

TK link for stock firmware

# Step 2: Connect to Wi-Fi

Once the stock firmware is flashed and your Upsy Desky is plugged into power, you should see a Wi-Fi network starting with `upsy-desky` nearby. Connect to it with your phone or laptop; the captive portal page should automatically appear but if it doesn't, you can go to `http://192.168.4.1` in your browser. If it still doesn't appear, make sure you are connected to the Upsy Desky's network.

Follow the instructions on this page to connect it to your Wi-Fi network.

# Step 3: Connect to Home Assistant

Once connected to your network, Home Assistant should automatically pick the device up and offer to add it. If it doesn't, make sure it's properly connected to Wi-Fi. Check your router's settings to get its IP and add an ESPHome integration to Home Assistant manually, if you need to.

If you don't use Home Assistant, you can still control your desk from the built-in web UI by navigating to its IP address or hostname in your browser.