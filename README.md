<a href="https://sensy-one.com"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/logo-dark.svg"><img alt="Sensy-One" src=".github/logo-light.svg" height="40"></picture></a>

# S1

[![Firmware](https://img.shields.io/github/v/release/sensy-one/S1?style=for-the-badge&label=firmware&color=2EA44F)](https://github.com/sensy-one/S1/releases/latest) [![Home Assistant](https://img.shields.io/badge/Home%20Assistant-ESPHome-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)](#get-started) [![Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

## Welcome

The S1 tells Home Assistant when someone is in a room, where they are and whether they are moving, using mmWave radar instead of a camera. Draw zones for the sofa, the desk or the bed, and your automations react to the part of the room that matters. It connects locally to Home Assistant, with no cloud account.

This repository holds the firmware and the setup guide.

> [!IMPORTANT]
> The S1 is no longer sold. We keep supporting it: this firmware stays maintained and updated for every owner. Our current sensors are the [S1 Basic](https://sensy-one.com/products/s1-basic), [S1 Pro (WiFi)](https://sensy-one.com/products/s1-pro-multi-sense-1) and [E1 Pro (PoE-WiFi)](https://sensy-one.com/products/e1-pro-multi-sense).

## Get started

### What you need

- A USB-C power supply and a USB-C cable.
- A 2.4 GHz Wi-Fi network and its password.
- A phone or computer with Wi-Fi, to set up the connection.
- Home Assistant with the ESPHome integration, on the same local network as the S1.

### 1. Power on

1. Place the S1 where you want to use it, facing the area you want to cover. You can fine-tune the position later, once you can see targets in the Zone Editor.
2. Connect it to the USB-C power supply.

### 2. Connect to your network

1. On your phone or computer, open the Wi-Fi settings and join the network **I am Sensy!**. It has no password.
2. The setup page opens by itself. If it does not, open `http://192.168.4.1` in your browser.
3. Select your 2.4 GHz network, enter the password and select **Save**.
4. Wait until **I am Sensy!** disappears. The sensor has now joined your network. Your phone or computer goes back to its usual Wi-Fi; if it does not, reconnect it.

A new sensor opens **I am Sensy!** straight away. If the sensor cannot reach its saved network for 1 minute, it opens **I am Sensy!** again, so you can enter new details.

If **I am Sensy!** never appears, the sensor is probably already connected to a network. Look for it in Home Assistant or in your router's list of connected devices.

### 3. Add to Home Assistant

1. In Home Assistant, go to **Settings > Devices & services**.
2. Under **Discovered**, find the ESPHome device named **Sensy One** followed by six characters from its MAC address, and select **Add**.
3. Confirm. Home Assistant does not ask for an encryption key, because the firmware does not use one.
4. Choose an area for the sensor and select **Finish**.
5. On the device page you see presence and movement for the whole room (**Any Presence**, **Any Movement**, **All Targets Count**), the same entities for each zone, and position and state for each tracked person. Setup is complete.

If the sensor is not discovered, select **Add integration**, choose **ESPHome** and enter the sensor's IP address. You find the IP address in your router's list of connected devices.

This can happen when Home Assistant and the S1 are on different networks or VLANs.

The **ESP32 | IP** entity shows the sensor's IP address, which you need for a manual update.

### 4. Draw your zones

The S1 has three detection zones and one exclusion zone. Each detection zone reports its own **Zone n Presence**, **Zone n Movement** and **Zone n Target Count**, so your desk, sofa or bed can each trigger their own automations. Use the exclusion zone for things that move on their own, such as a fan or a curtain. The sensor ignores everything inside it.

In Home Assistant, use the [Zone Editor](https://github.com/sensy-one/home-assistant-addons). In the add-on store it is listed as **S1 Zone editor**. This is the same tool. The add-on needs Home Assistant OS or a Supervised install, and at least one floor in Home Assistant for the floorplan. Create floors under **Settings > Areas, labels & zones**.

Install the Zone Editor:

1. Open [Add the Sensy-One add-on repository to Home Assistant](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsensy-one%2Fhome-assistant-addons) and confirm, or add it by hand:
   1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
   2. Open the menu (three dots, top right), select **Repositories**, add `https://github.com/sensy-one/home-assistant-addons` and close the dialog.
2. Find **S1 Zone editor** in the **Sensy One Add-ons** section, select **Install** and wait until the installation finishes.
3. Select **Start** and turn on **Show in sidebar**.

Draw the zones:

1. Open **S1 Zone editor** from the sidebar, open the **Device** list and select your S1. **Live Targets** shows the people it detects right now, with the sensor's field of view and its zones. Walk around the room and check that the targets follow you.

<details>
<summary>Optional: Place the S1 on a floorplan</summary>

1. Select **Floorplan** and select a floor in the **Floor** list.
2. In the toolbar at the bottom right, select the **Walls** tool and click to place wall points. Right-click to end a wall and start a new one.
3. Select the **Sensors** tool, select your S1 and click where it is mounted. Use the field-of-view handles to turn it until it faces the same way as the real sensor.
4. Select **Save** to store the floorplan.

In Floorplan view, draw zones with the **Zone polygon** tool.

</details>

2. Select **Zone 1**, **Zone 2**, **Zone 3** or **Exclusion Zone**.
3. Click on the map to add points, up to eight per zone. Drag a point to move it, click an edge to add a point, and right-click a point to remove it. A zone needs at least three points to work.
4. Select **Save**. All four zones are written to the sensor, so they keep working after a restart and when the Zone Editor is closed.
5. Walk through the room again and check the result in **Live Targets**. Your zones are active.

If left and right look swapped in the Zone Editor, turn on **RADAR | Flip Y Axis** on the device page in Home Assistant. For more on the Zone Editor, see the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository.

<details>
<summary>Optional: Run the Zone Editor in Docker</summary>

If your Home Assistant runs without add-ons, for example Home Assistant Container, run the Zone Editor as a Docker container instead. Follow the Docker steps in the [Zone Editor](https://github.com/sensy-one/home-assistant-addons) repository, then open `http://<docker-host-ip>:8099` in your browser and continue from the **Device** list in item 1 of the zones list.

</details>

## Firmware updates

> [!WARNING]
> Keep the S1 powered until it has restarted on the new firmware.

New firmware is published on the [Releases page](https://github.com/sensy-one/S1/releases). An update in Home Assistant or from the web page keeps your settings and zones.

### Update in Home Assistant

This needs firmware v1.2.10 or newer. The S1 checks GitHub for a new release every 6 hours, so it needs internet access.

1. When an update is available, Home Assistant shows it under **Settings > Updates** and on the device page as **ESP32 | Firmware Update**.
2. Select the update and then **Install**. Nothing is installed until you do.
3. The sensor downloads the firmware from GitHub and installs it. Wait until the sensor restarts. **ESP32 | Firmware Update** on the device page now shows the new version. Your settings and zones are kept.

If the S1 has no **ESP32 | Firmware Update** entity, it runs firmware older than v1.2.10. Update it by hand once first: see **Optional: Update by hand from the web page** under [Other ways to update](#other-ways-to-update).

### Other ways to update

<details>
<summary>Optional: Update by hand from the web page</summary>

This needs firmware v1.1.4 or newer. Use it when the S1 has no **ESP32 | Firmware Update** entity. After one update by hand, new releases appear in Home Assistant.

1. Download the file ending in `.firmware.ota.bin` from the [latest release](https://github.com/sensy-one/S1/releases/latest).
2. Open the sensor's web page: in Home Assistant, go to **Settings > Devices & services > ESPHome**, select the S1 and select **Visit**, or open `http://<sensor-ip>` in your browser.
3. Under **OTA Update**, choose the file and select **Update**.
4. Wait until the sensor restarts. If the page stops responding, refresh it. The sensor then comes back online in Home Assistant. In Home Assistant, **ESP32 | Firmware Update** on the device page now shows the new version.

</details>

<details>
<summary>Optional: Recover or update over USB</summary>

Use this if the sensor no longer starts or cannot be reached over Wi-Fi, or to update from firmware older than v1.1.4.

1. Download the file ending in `.firmware.factory.bin` from the [latest release](https://github.com/sensy-one/S1/releases/latest).
2. Connect the S1 to your computer with a USB-C data cable. Some cables only charge.
3. Open [ESPHome Web](https://web.esphome.io/) in Chrome or Edge, select **Connect** and choose the serial port of the sensor.
4. Select **Install**, choose the `.firmware.factory.bin` file and wait until it finishes.
5. Set up Wi-Fi again as in [step 2](#2-connect-to-your-network).

You do not need an ESPHome setup for this. ESPHome Web is only used to write the file.

</details>

---

Questions or ideas? Join the community on Discord or open an [issue](../../issues).

[![Join our Discord](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv9%2Finvites%2FTB78Wprn66%3Fwith_counts%3Dtrue&query=%24.approximate_member_count&suffix=%20members&label=Join%20our%20Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.com/invite/TB78Wprn66)

[sensy-one.com](https://sensy-one.com) · [Licence](LICENSE)
