---
title: GPS reception and the GPS information screen
product: Hectare Mini
language: en
firmware: 2.2.8
url: https://docs.agriwelt.com/en/mini/gps-receiver.html
---

# GPS reception and the GPS information screen

How the Hectare Mini takes the travel speed from its built-in GPS receiver, what the colour of the satellite icon means, and how to read the GPS information screen.

The panel has a GPS receiver built in. It gives the travel speed where the drill has no wheel or radar sensor, or alongside one. While the receiver has a valid fix, the speed comes from GPS. What happens when the fix is lost depends on whether a wheel sensor is connected and on the firmware version — see [Wheel sensor and GPS together](#wheel-sensor-and-gps-together).

The receiver is switched on by the profile item **GPS**: **UBX** for the built-in receiver (the normal setting) or **NMEA**; **“No”** switches it off and hides the satellite icon.

> **IMPORTANT**
>
> **GPS needs a speed sensor in the profile.** Without one, the **GPS** item snaps back to **“No”** when the profile is saved. On a drill without a drive wheel it is enough to set **“Speed”** to **“Control panel”** without connecting a sensor there — this takes no place on the sensor network. Then, if the GPS signal is lost, the panel shows no travel speed until reception returns.

## Wheel sensor and GPS together

Two items of the [profile](profile.md) decide where the travel speed comes from, and they are set separately. **“Speed”** says whether a wheel sensor is connected, and where. **“GPS”** switches the built-in receiver on. **“Control panel”** under **“Speed”** means the speed input of the Hectare Mini itself.

| **The machine has** | **“Speed”** | **“GPS”** | **The speed comes from** |
| --- | --- | --- | --- |
| A wheel sensor, GPS not wanted | **“Control panel”** | **“No”** | The wheel sensor. |
| No wheel sensor | **“Control panel”**, nothing connected to the speed input | **“UBX”** | GPS only. |
| A wheel sensor and GPS | **“Control panel”** | **“UBX”** | GPS; the wheel sensor is the reserve. |

A simulated speed — **“Imitation, km/h”** of the [speed sensor](speed-sensor.md#imitation) — has priority over both.

### When the satellites are lost

**From firmware 2.2.10** the panel changes to the wheel sensor by itself:

| **What happens** | **The speed comes from** | **What you see** |
| --- | --- | --- |
| The receiver has a valid fix. | GPS | The satellite icon with the number of satellites. |
| No fix for 2 seconds in a row — jamming, forest, a shed — or the receiver is silent. | The wheel sensor | The satellite icon is red. While seeding, the alarm **“Working without GPS signal!”** appears once for each loss — [Speed sensor alarms](alarms-speed-sensor.md#working-without-gps-signal). |
| The fix holds again for 3 seconds in a row. | GPS again | The alarm goes by itself. |

The two short delays keep a flickering signal from switching the speed back and forth. Distance and area are not counted twice at the change-over.

On a machine **without a wheel sensor** there is nothing to change to: the panel shows no travel speed until the satellites return. The alarm is not shown; the red satellite icon and the row alarms tell you.

**In firmware up to 2.2.9** the wheel sensor takes over only when the receiver falls silent altogether. While the receiver answers but has no fix, the speed is 0 although the wheel turns, and no message is shown — only the red satellite icon.

> **TIP**
>
> Where GPS reception is unreliable — jamming, wooded fields — fit a wheel sensor and switch both on. GPS does the work, the wheel sensor is the reserve, and seeding does not stop.

## The satellite icon

The icon stands at the right edge of the home screen, with the number of satellites used in its lower right corner.

![The satellite icon in its states: receiver silent, no fix, 3, 6 and 12 satellites.](figures/gps-satellite-icon)

| **Colour** | **Meaning** |
| --- | --- |
| Red | The receiver does not answer, or it answers without a valid fix — normal indoors and just after switch-on. The number is not shown while the receiver is silent. |
| Grey | Valid fix, fewer than 5 satellites. |
| Yellow | Valid fix, 5 to 7 satellites. |
| Grey | Valid fix, 8 satellites or more. The two grey states differ only by the number. |

## The information screen

To open it, hold **“MENU”** on the home screen, select the satellite icon with **“UP”** / **“DOWN”** and press **“MENU”**.

::: {.anatomy fig="gps-information-screen"}
1. **“GPS signal:”** **“Yes”** if the receiver answers, otherwise **“No”**.
2. **Satellites** — the number seen and the number used in the fix.
3. **Speed** — the speed as the seeding uses it. Below 0.5 km/h it shows 0 km/h, so that a drill standing still does not count area.
4. **raw** — the unfiltered speed, and whether the fix is valid.
5. **UTC** — date and time from the receiver; zeros before the first valid fix.
6. **Reception counters.** With **NMEA**: bytes received, valid sentences, checksum errors and the baud rate found; with **UBX**: bytes, frames and errors.
7. **ring drop** — bytes lost in the receive buffer. A rising figure means the connection to the receiver is disturbed.
8. **BACK** leaves the screen.

The GPS information screen, receiver set to NMEA, on the bench.
:::

The screen only shows; nothing on it can be changed, and no access code is needed.
