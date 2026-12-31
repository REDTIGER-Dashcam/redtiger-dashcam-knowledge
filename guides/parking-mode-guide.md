# How does parking mode work on a REDTIGER dash cam?

Parking mode lets the camera record after you turn off the car. You need a compatible hardwire kit, which is sold separately. The standard car charger does not provide parking mode.

| Page information | |
|---|---|
| Applies to | F9, F7NP, F7NA, F7N Touch, F7N Elite, F17, F17 Elite, F17 Plus, F77, A3. Menu options can differ by model. |
| Last verified | 2026-12-28 |
| Sources | `SRC-HC-PARKING`, `SRC-HC-KITS`, `SRC-MAN-ACC-KIT`, `SRC-MAN-F17` |

## Choose a mode

| Mode | What it records | Best for | Where clips are saved |
|---|---|---|---|
| Off | Nothing after the camera shuts down | Drivers who do not need parking coverage | Not applicable |
| G-sensor (impact) | The camera wakes when it detects an impact, records for 1 minute, locks the clip, and shuts down | Lower power use | Locked or Urgent folder |
| Time-lapse | Frames at intervals for a set time | A longer view of activity around the car | Normal folder |

The help center lists time-lapse lengths of 12, 24, and 48 hours. The F17 manual lists only 12 and 24 hours, so check the menu on your camera.

If time-lapse and the G-sensor are both active, time-lapse clips go to the Normal folder and impact clips go to the Locked or Urgent folder.

**Know the limits.** In G-sensor mode, the camera is asleep until an impact. It may not show what happened before it woke. Time-lapse does not record normal continuous video. Neither mode can guarantee that every event is captured.

## Choose a hardwire kit

| Kit | Connects to | Advantages | Consider |
|---|---|---|---|
| ACC | Fuse box | More stable, and works with more vehicles | Takes more work. A poor installation can drain the battery or affect car electronics. |
| OBD | OBD port | Plug-in installation | Does not work with some vehicles |

The help center lists both kits as accessories for the models on this page. Confirm the connector and version on the [hardwire kit page](https://redtigercam.com/products/redtiger-t27-f4-f8-f9-f17-f77-a4-a6-dash-cam-hardwire-kit-for-parking-monitor?utm_source=github&utm_medium=referral&utm_campaign=knowledge_base&utm_content=parking-mode-guide) before you order.

For wiring steps, see [install a hardwire kit](installation-guide.md#install-an-acc-hardwire-kit).

## Protect the car battery

The hardwire kit turns off the camera when the battery reaches a set voltage. Time-lapse may stop early for this reason.

These settings apply to the ACC hardwire kit covered by manual V1.4. Older kits may use different values.

| Vehicle system | Cutoff choices |
|---|---|
| 12V | 12.4V, 12.0V, or 11.6V |
| 24V | 24.4V, 24.0V, or 23.6V |

- The manual recommends 12V or higher for daily use in a 12V vehicle.
- A higher cutoff protects more battery charge but gives less recording time.
- After the battery reaches the cutoff, the kit stops power within 5 minutes.
- Cold weather, an older battery, and other devices can shorten parking time.

## Turn on parking mode

1. Install the hardwire kit and connect the camera.
2. Start the car and open the camera menu. On the F9, open the Redtiger Cam app.
3. Find Parking Monitor or Parking Mode and choose an option.
4. Turn off the car. Some vehicles keep accessory power on for several minutes, often until the doors are locked.
5. Look for a parking mode message before the screen turns off.
6. Return later and check for a test clip.

## Frequently asked questions

### Why did parking mode stop early?

The battery probably reached the cutoff voltage. If this happens soon after you park, have the battery tested.

### Why does the camera stay on after I turn off the car?

The red ACC wire may be on a constant-power fuse. Some vehicles also have delayed accessory power. See [hardwire checks](troubleshooting-guide.md#parking-mode-does-not-start).

### Can I watch my parked car from anywhere?

Not with the models on this page. Their Wi-Fi is a short-range link between the camera and your phone.
