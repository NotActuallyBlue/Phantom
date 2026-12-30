<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/ghostwerks_lockup_dark_bg.png">
    <img src="img/ghostwerks_lockup_light_bg.png" width="320" alt="Ghostwerks">
  </picture>
</p>

# Phantom

**Your car. Your gauges. Your numbers.**

Phantom puts what your ECU and DSG are doing right in front of you, looking the way you want it to. Pick your gauges, your colors, even
your own picture behind them. Go make a pull, see the numbers, then go beat them.

A 4.3-inch touchscreen, one cable to the OBD port and a free app on your phone, for VW and Audi Simos cars. Plug it in and it finds your
ECU and DSG by itself.

I built the first one for my own GTI, exactly how I wanted it, and I'm still fine-tuning it. Now make yours.

*Ghostwerks*

[Website](https://notactuallyblue.github.io/Phantom/) · [Order](#order) · [Make it yours](#make-it-yours) · [On the road](#on-the-road) · [PhantomLOG](#phantomlog-the-app) · [What you need](#what-you-need) · [Setup](#setup) · [Good to know](#good-to-know)

<p align="center"><img src="img/cluster.png" width="600" alt="Phantom's Cluster layout: a boost dial with oil temp and ignition beside it"></p>
<p align="center"><img src="img/focus.png" width="266" alt="Focus layout"> <img src="img/quad.png" width="266" alt="Quad layout"> <img src="img/six.png" width="266" alt="Grid layout"></p>

## Make it yours

Swipe between a full cluster, one huge number, four or six, and put the gauges you care about on each: boost, oil temp, IAT, knock and more.

Six for night, five for day, and it can swap on its own. Or make your own in PhantomLOG with your colors and your own picture behind the
gauges.

<p align="center"><img src="img/themes.png" width="820" alt="The eleven built-in themes"></p>

Change the needle, the dial scale, the number font and the cards to match your interior.

<p align="center"><img src="img/styles.png" width="820" alt="Three cluster styles and the card layout"></p>

## On the road

* **Stock or tuned, it sorts itself out.** It reads your ECU and DSG and picks the values to match: HSL when your tune has it, Mode 22
  otherwise. No lists to load.
* **It yells before you have to look.** Set your own limits. Knock, coolant and oil warn even when they aren't on the screen.
* **Built for pulls.** Shift lights, a boost target mark, a lower redline while the oil is cold, and a readout after a recorded pull:
  wheel horsepower estimate, peak boost, knock and IAT rise.
* **Stays out of your way.** Touch locks while the car moves, except Record and Stop. Ghost mode keeps the screen dark until it matters.
* **Flash with it on.** Works with Simos.app for logging and flashing, and shows you where the flash is.
* **One tap to log**, and a summary of the drive's peaks when you shut the car off.

<p align="center"><img src="img/screens.png" width="820" alt="After a pull, the drive summary with the car off, and the flashing screen"></p>

## PhantomLOG, the app

Free for Android. It records your logs and sets up your Phantom.

<p align="center"><img src="img/app.png" width="820" alt="PhantomLOG: the car screen, a pull, fault codes and the theme maker"></p>

* Logs the engine and DSG together into CSV files in the same layout as Simos.app logs.
* Checks every pull: knock, boost against target, fuel pressure, lambda, intake air and wheelspin.
* Graphs, compare, a road dyno and your route on a map, right on the phone.
* Reads and clears ECU and DSG fault codes.
* Changes your Phantom's theme, layout and settings, and installs its updates.

PhantomLOG never tunes or flashes your car. The **.apk** will be on [Releases](../../releases) before the first units ship.

## What you need

* A **VW or Audi with a Simos 18 ECU** (18.1, 18.6, 18.10): Mk7 and 7.5 GTI and Golf R, GLI, Audi A3 and S3 and their relatives.
  **Mk8 (Simos 19)** reads over Mode 22. Other cars may show only the basic OBD2 readings.
* An **Android phone**, Android 8 or newer, 64-bit. No iPhone app yet.

## Setup

1. Plug the cable into the OBD port, under the dash to the left of the steering column.
2. Mount the screen where it doesn't block your view or an airbag, and tuck the cable away from the pedals. Keep it off the windshield
   pillar's airbag.
3. Turn the ignition on. The first time, give it a moment to find your car.
4. Install PhantomLOG, open it and connect. If the screen isn't accepting connections, tap it.

## Good to know

* **Flashing:** keep a battery charger on the car, ignition on and engine off, and leave the unit alone until the flash is done.
  Flashing is at your own risk.
* **Bluetooth has no password.** The unit accepts new connections only for a short time after it starts or you tap it.
* **One app at a time.** While PhantomLOG is connected, Simos.app can't connect.
* **It sleeps** a few minutes after the car does.
* **Don't open or rewire it.** Damage from rewiring isn't covered.
* **Safety.** Set it up while parked, keep your eyes on the road, and trust your car's own warning lights first.
* Modifying a vehicle's emissions equipment or emissions-related software can be illegal for road use where you live. You are
  responsible for following your local law.

## Order

**$229**, or **$159 early adopter** for a limited number of units, with free shipping. In the box: the Phantom with its OBD cable
attached. Bring your own mount—the back uses a standard MagSafe-style magnetic ring, so any MagSafe car mount works
([here's the simple one I use](https://www.amazon.com/dp/B0GHY6D5B2), not affiliated). PhantomLOG is a free download.

Orders and support are in the [Ghostwerks Discord](https://discord.gg/29geAu5vHn). Ships to the continental US and Canada.

## Legal

Volkswagen, Audi, Golf, GTI, Android, Bluetooth and the other names used here belong to their owners. Phantom isn't affiliated with or
endorsed by them. Simos.app is a separate product by its own developer; Phantom works alongside it and is not made, sponsored, endorsed
or supported by that developer.

Phantom and PhantomLOG are all rights reserved (`LICENSE`). What others made is listed with its licenses in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), and inside the unit and the app.
