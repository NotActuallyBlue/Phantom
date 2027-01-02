<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/ghostwerks_lockup_dark_bg.png">
    <img src="img/ghostwerks_lockup_light_bg.png" width="320" alt="Ghostwerks">
  </picture>
</p>

# Phantom

**Your car. Your gauges. Your data.**

Phantom is a 4.3-inch touchscreen display that plugs straight into your OBD port, paired with the free **PhantomLOG** Android app.
Plug it in and it identifies your ECU and DSG automatically. Make a pull, read your data, then go beat it.

Purpose-built for drivers who want clean gauges and real data—not a cluttered pod or a monthly subscription. Assembled by hand in the US.

*Ghostwerks*

[Website](https://notactuallyblue.github.io/phantom/) · [Order](#order) · [Make it yours](#make-it-yours) · [On the road](#on-the-road) · [PhantomLOG](#phantomlog) · [Requirements](#system-requirements) · [Quick Start](#quick-start) · [Important Notes](#important-notes)

<p align="center"><img src="img/cluster.png" width="600" alt="Phantom's Cluster layout: a boost dial with oil temp and ignition beside it"></p>
<p align="center"><img src="img/focus.png" width="266" alt="Focus layout"> <img src="img/quad.png" width="266" alt="Quad layout"> <img src="img/six.png" width="266" alt="Grid layout"></p>

## Make it yours

Swipe between four built-in layouts—**Cluster**, **Focus**, **Quad**, and **Grid**—or design a drag-and-drop **Custom** layout in
PhantomLOG with up to six gauges arranged how you want. Configure any channel (boost, oil temperature, IAT, knock, and more) and rename
gauge labels directly on Phantom's touchscreen.

Choose from twelve built-in themes (seven night—led by the signature Ghostwerks palette—and five day, with automatic day/night switching)
or build a custom theme in PhantomLOG with per-element color control (shift lights, needles, bars, numbers, warnings, and menus), a
background photo, and a custom full-screen startup image.

<p align="center"><img src="img/themes.png" width="820" alt="The twelve built-in themes"></p>

Customize needle styles, dial scales, number fonts, and card borders to match your interior.

<p align="center"><img src="img/styles.png" width="820" alt="Three cluster styles and the card layout"></p>

## On the road

* **Automatic ECU & DSG detection.** Stock or tuned, Phantom identifies your ECU and DSG automatically and selects the matching PID list:
  HSL when your tune supports it, Mode 22 otherwise. No configuration files to load.
* **Off-screen limit alerts.** Configure custom warning thresholds directly on screen. Knock, coolant, and oil alerts surface in a top
  banner even when those gauges are not on the active page.
* **Pull-ready telemetry.** Shift lights, boost target indicator, cold-oil redline protection, and a post-pull summary card that surfaces
  right after a pull (and again when you stop) displaying road-dyno whp, peak boost, knock, and IAT rise.
* **Drive-safe touch lock & Ghost Mode.** Touch input locks automatically while moving (keeping Record and Stop active). Ghost Mode keeps
  the display dark until a warning, high rpm, or a tap wakes it.
* **Simos.app & Simos Tools pass-through.** Log or flash your tune through Phantom with Simos.app or Simos Tools—with one-tap handoff from
  PhantomLOG and an automatic live flash-status screen while a tune writes.
* **Flexible session logging.** Start and stop PhantomLOG from the touchscreen—or configure automatic connection (Android 12+) and
  automatic pull or every-drive recording—with peak drive values shown as soon as the engine stops.

<p align="center"><img src="img/screens.png" width="820" alt="After a pull, the drive summary with the car off, and the flashing screen"></p>

## PhantomLOG

Free companion app for Android. No account or subscription required.

<p align="center"><img src="img/app.png" width="820" alt="PhantomLOG: the car screen, a pull, fault codes and the theme maker"></p>

* Logs ECU and DSG data together into standard Simos.app-compatible CSV files.
* Connects automatically when you start the car (Android 12 or newer; one-time setup in Settings).
* Flexible recording modes: log manually from Phantom or your phone, save every pull automatically, or record every drive.
* Auto-deletes old logs by number, by age, or both, if you turn it on. Logs with a note are always kept.
* Analyzes every pull automatically for knock, boost against target, fuel pressure, lambda, IAT, and wheelspin.
* Built-in graphing, log comparison, road dyno, and GPS route map directly on your phone.
* Reads and clears active, stored, and pending ECU and DSG fault codes.
* Customizes Phantom themes (including per-element colors, background photos, and custom startup images), drag-and-drop layouts, and limits,
  checks for app updates daily, and installs firmware updates over Bluetooth.
* Asks before it sends a problem report after a crash or a cut-off update or flash, and lets you read it first
  ([Privacy](https://notactuallyblue.github.io/privacy/)).
* One-tap handoff to Simos.app or Simos Tools right from the Car tab—releases Bluetooth automatically and reconnects when you return.

PhantomLOG is for logging and diagnostics only—it never tunes or flashes your vehicle. Download the signed Android **.apk** from
[Releases](../../releases/latest) *(PhantomLOG downloads `phantom.bin` firmware updates automatically—you only need the `.apk`)*.

## System requirements

* **Simos 18 vehicles (Mode 22, and HSL with a tune that supports it):** Mk7 and Mk7.5 GTI, Golf R, GLI, Audi A3 and S3, and Simos 18.1 / 18.6 / 18.10 platforms.
  **Mk8 (Simos 19)** is supported over Mode 22. Non-Simos vehicles may display standard OBD2 parameters only.
  [Look up your ECU or DSG version](https://notactuallyblue.github.io/supported/).
* **Companion phone:** Android 8 or newer (64-bit); automatic connection requires Android 12 or newer. iOS is not supported yet.
* **Mounting:** Integrated rear magnetic ring fits standard MagSafe car mounts (mount sold separately;
  [recommended mount](https://www.amazon.com/dp/B0GHY6D5B2), not affiliated).

## Quick start

1. Plug the OBD cable into the diagnostic port under the dash to the left of the steering column.
2. Mount the display clear of your sightline and airbags (keep clear of the A-pillar airbag) and route the cable away from the pedals.
3. Switch the ignition on. On first startup, allow a moment for automatic ECU and DSG detection.
4. Open PhantomLOG on your Android phone and connect. If the unit is not accepting connections, tap the screen.

## Important notes

* **Flashing precautions:** Simos.app and Simos Tools handle flashing while Phantom provides the OBD connection. Connect a battery charger,
  keep ignition ON (engine OFF), and leave the unit undisturbed until flashing completes. Flashing is at your own risk.
* **Firmware updates (PhantomLOG only):** Simos Tools may display a firmware update notice (`v1.09`) intended for a different adapter—tap OK
  to dismiss it. Only install Phantom firmware updates through PhantomLOG; never flash firmware made for another dongle.
* **Switching apps:** Only one Bluetooth host connects at a time. Use the one-tap Simos.app / Simos Tools handoff on PhantomLOG's Car tab
  (or the Settings toggle when connecting from another phone or computer).
* **Support channels:** For Phantom, its firmware, or PhantomLOG, ask in the [Ghostwerks Discord](https://discord.gg/29geAu5vHn). For
  Simos.app, Simos Tools, or tuning questions, ask in those apps' own support channels.
* **Bluetooth pairing:** No PIN required. The unit accepts new connections briefly after startup or a screen tap.
* **Automatic sleep:** Enters low-power sleep a few minutes after vehicle shutdown.
* **Enclosure integrity:** Do not open or rewire the unit; electrical damage from modification is not covered.
* **Safety:** Configure while parked, keep your eyes on the road, and always rely on factory warning indicators first.
* **Emissions compliance:** Modifying emissions equipment or software may be illegal for road use in your jurisdiction. Compliance with
  local law is your responsibility.

## Order

**$159 Early Adopter** *(limited initial run; standard MSRP **$229**)* with free shipping across the continental US and Canada.

* **In the box:** Phantom display unit with integrated OBD cable. PhantomLOG is a free download.
* **Fulfillment:** Assembled to order; typical lead time is 3–4 business days before dispatch.
* **Support & replacement:** All sales are final. If you experience a hardware issue, open a support ticket in Discord—we will repair or
  replace your unit.

Order directly via the [Ghostwerks website](https://notactuallyblue.github.io/phantom/#order) or open a private ticket in the
[Ghostwerks Discord](https://discord.gg/29geAu5vHn).

## Legal

Volkswagen, Audi, Golf, GTI, Android, Bluetooth, MagSafe, and other names used here belong to their owners. Phantom is not affiliated
with or endorsed by them. Simos.app and Simos Tools are separate products by their own developers. They don't make, sponsor, endorse,
or support Phantom, and Ghostwerks doesn't endorse or support them.

Phantom and PhantomLOG are all rights reserved (`LICENSE`). Third-party components and licenses are listed in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), as well as inside the unit and app.
