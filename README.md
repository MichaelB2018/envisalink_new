# Vista Programmer: Envisalink Programming Interface for Home Assistant

**Program your Honeywell/ADEMCO Vista 20P alarm panel from your browser, right inside Home Assistant.** No installer laptop, no serial cable, and no typing long `*58` field sequences on a two-line keypad.

The add-on reads every programmable setting from the panel (zones, delays, reporting, users, keypads, custom words) and shows it as a clear, editable web UI. Change a setting, click **Save**, and the add-on types the exact keypad sequence for you. It reads the panel's display back to confirm each step.

![Zone configuration](addon/envisalink_programming_interface/images/3%20-%20Zones%20Settings.png)

> **About this fork:** The `envisalink_new` integration code here is identical to the official [ufodone/envisalink_new](https://github.com/ufodone/envisalink_new) release (v1.2.3-beta1). **The only addition in this repository is the add-on** in [`addon/envisalink_programming_interface`](addon/envisalink_programming_interface/README.md). The earlier connection-stability fixes were dropped after EyezOn's EVL firmware 1.5.222 fixed the root cause ([ufodone/envisalink_new#237](https://github.com/ufodone/envisalink_new/issues/237)).

## Why use it?

| Without the add-on | With Vista Programmer |
|---|---|
| Look up field numbers in a 100+ page installer manual | Every setting is labelled in plain English, with a short explanation |
| Build zone names word by word from a vocabulary index | Pick words from dropdowns; the add-on looks up the vocabulary numbers |
| No way to see the whole configuration at once | Full panel snapshot: zones 1–48, delays, reporting, users, and keypads |
| Paying an installer to change an entry delay or rename a zone | Make the change yourself in seconds |
| Event log read entry by entry on the keypad | Event log decoded into readable Contact ID descriptions |
| Panel clock drifts after power outages | One-click clock sync from your browser |

## Highlights

- **Runs inside Home Assistant.** It opens from the HA sidebar through Ingress, so there's no extra port to open and no separate login.
- **Works alongside your alarm integration.** It uses the existing `envisalink_new` connection, so arming, disarming, and zone monitoring keep working outside programming sessions.
- **Live keypad mirror.** An LCD display with READY, ARMED, BYPASS, TROUBLE, ALARM, FIRE, and PROG LEDs stays visible on every screen.
- **Full configuration sync.** One click reads the whole panel in about 3–6 minutes. After that you can browse everything instantly.
- **Safe by design.** The add-on always exits programming mode when it finishes and has a built-in **Recovery** button. Each save shows step-by-step panel feedback.

## Screenshots

### Welcome and sync

On first launch, the add-on explains what happens during the sync and reads the full panel configuration.

![Welcome screen](addon/envisalink_programming_interface/images/2%20-%20Welcome%20Screen.png)

### Zones

Edit zone type, zone name (three-word descriptors), hardwire type, response time, report code, and partition. You can also bypass or un-bypass a zone directly from the table. Zones are grouped as Hardwired (1–8), Expansion (9–16), and Wireless (17–48).

![Zones](addon/envisalink_programming_interface/images/3%20-%20Zones%20Settings.png)

### System settings

Fire and bell timeouts, exit and entry delays for both partitions, and panel clock read and sync. Each setting is explained in plain English, with its field number.

![System settings](addon/envisalink_programming_interface/images/4%20-%20System%20Settings.png)

### Virtual keypad

A full keypad with function keys, passed straight through to the panel, plus **Exit Prog** and **Recovery** buttons.

![Virtual keypad](addon/envisalink_programming_interface/images/5%20-%20Virtual%20Keypad.png)

### Installer code prompt

Enter your installer code (and optionally a user code) once. You can choose to remember them on this device, and codes are masked in the Sniffer output.

![Start screen](addon/envisalink_programming_interface/images/1%20-%20Start%20Screen.png)

## All features

| Tab | What you can do |
|---|---|
| **Zones** | Type, name, hardwire type, response time, report code, partition, live bypass, and bypass scan |
| **System** | Account number, fire/bell timeout, exit and entry delays (partitions 1 and 2), panel clock read and sync |
| **Custom Words** | Edit the 10 custom vocabulary words and the 2 partition names |
| **Reporting** | Phone and pager numbers, account numbers, report format, pager configuration |
| **Users** | Add, change, or delete user codes 03–49 with authority level and partition; change the installer and master codes |
| **Keypads** | Enable keypads 2–8 and set their partition and sound options |
| **Event Log** | Fetch 5–100 entries, decoded from Contact ID codes, with raw data alongside |
| **Virtual Pad** | Full keypad passthrough plus a programming-mode recovery button |
| **Sniffer** | Live record of every display change, for troubleshooting and exploring panel behaviour |

## Requirements

- **Panel:** Honeywell/ADEMCO **Vista 20P** (primary target). The Vista 15P should also work. DSC panels are not supported.
- **Interface:** EyezOn **Envisalink 3 or 4**
- **EVL firmware:** **1.5.222 or later** (stable release). Earlier firmware (around 1.5.217–1.5.221) can stall or drop the TPI session, which interrupts programming sessions ([ufodone/envisalink_new#237](https://github.com/ufodone/envisalink_new/issues/237)). To update, log in to the [EyezOn portal](https://portal.eyezon.com/app/index.php), open **Details → General Status**, and request the firmware update.
- **Home Assistant:** an installation with the Supervisor (HA OS or Supervised), because add-ons require it
- **Integration:** [`envisalink_new`](https://github.com/ufodone/envisalink_new) installed and configured (recommended mode). A direct-to-EVL fallback mode is also available.

## Installation

1. In Home Assistant, go to **Settings → Add-ons → Add-on Store**.
2. Open the **⋮** menu → **Repositories**, and add:

   ```text
   https://github.com/MichaelB2018/envisalink_new
   ```

3. Find **Envisalink Programming Interface** in the store and click **Install**.
4. Turn on **Show in sidebar**, then click **Start**.
5. Open **Vista Programmer** from the sidebar, enter your installer code, and click **Sync Panel Config**.

Entity IDs for the keypad sensor and alarm panel are detected automatically. For manual installation, connection modes, the user guide, and troubleshooting, see the full [add-on documentation](addon/envisalink_programming_interface/README.md).

## Before you start

> [!WARNING]
> Syncing and saving put the panel into **installer programming mode**. While it's in programming mode, **zones are not monitored**. If power, the network, or Home Assistant fails mid-session, the panel can stay in programming mode until someone presses `*99` on a physical keypad. Always keep a physical keypad within reach, and only use this add-on if you're comfortable with Vista installer programming. Use at your own risk.

---

# EyezOn Integration for Home Assistant (upstream, unchanged)

The section below is the official `envisalink_new` documentation from [ufodone/envisalink_new](https://github.com/ufodone/envisalink_new). For integration issues, use the upstream repository.

A modernized version of the Home Assistant `envisalink` integration.

My original intent was to submit these changes back HA core to update the aging `envisalink` integration. However, the scope of the changes got large which meant that the effort to them back into HA core would to be very time consuming. I don't expect to be able to commit the time required to get these changes back into HA core so this integration will unfortunately remain only available through HACS for the foreseeable future.

## Supported devices

- **Envisalink 3/4 for DSC and Honeywell panels**
- **Uno IP Hybrid panels**

## Current changes include:

- Full support for UI configuration flow (configuration.yaml to be deprecated)
- Support for multiple envisalink devices
- Entities now have unique IDs allowing configuration/customization via the UI
- Zone bypass switch support for DSC panels
- Auto-discovery of EVL version and panel type (DSC/HONEYWELL)
- New algorithm on for Honeywell systems to better handle zone open/close status
- Several panel and zone attributes have been promoted to entities
- Support for low battery warnings for wireless sensors on DSC systems. Requires a [specific](https://github.com/ufodone/envisalink_new/issues/63#issuecomment-1888344880) firmware version.
- Refactoring of the underlying pyenvisalink package including
  - Sequential queueing of commands to the EVL including retry on errors (which applicable) and timeouts
  - Ability to query EVL firmware version and MAC address
  - Update of asyncio network handling to use Streams rather than low-level APIs
- Many other small feature additions and bug fixes.

## Installation

### Install using [HACS](https://hacs.xyz/docs/setup/prerequisites)

You need to add this repository to the custom repository page in HACS before you can install this integration.
To do so first go to the HACS Integrations page. From there click the menu in the top right with the 3 dots.
Use this URL for the repository `https://github.com/ufodone/envisalink_new` and select `integration` for the category. After you add the custom repository, just search for `EyezOn` in HACS and install it. Installation will complete after you reboot Home Assistant.

## Configuration

### Config flow

Configuration of the integration has been upgraded to use HA's config flow (via the UI). To add an envisalink device, go to `Settings -> Devices & Services`, click `Add Integration` at the bottom left of the screen and search for `envisalink_new`. This will then prompt you for basic information about the EVL device. Newly added is an `Alarm Name` which is used to prefix the entities created for your EVL.

Because it is not possible to discover the number of zones and partitions of the alarm system automatically, it will default to creating no zones and a single partition (1). To adjust the setup to match your system, click the `Configure` button on the newly created device and define the available zones and partitions. The zone and partition list accepts a comma separated list of numerical zones/partitions as well as ranges. For example:

```
1-2,4-8,16-18,20-29
```

Unlike the old configuration.yaml approach, the integration will create its own names for the entities it creates based on the `Alarm Name` setting you provided. These can all be changed using the normal HA method (e.g. find the entity in the UI, click it, go to Settings and make any necessary changes).

### configuration.yaml

This method of configuring the integration is still available but is meant primarily to allow for easy upgrades for people using the original integration. On startup, the integration will look for the presence of the configuration and import it into a config entity. The intent here is that once setup, all your entity names, etc. If you subsequently change the configuration.yaml, the next HA restart will re-sync your changes into the config entity. However, it is recommended that once the initial import has been done and confirmed working that the entries in configuration.yaml are removed.

Because the name of the integration has been changed (for now) to avoid conflict with the official packaged version, you will need to change your `envisalink` heading to `envisalink_new` so that this HACS integration will pick it up.
