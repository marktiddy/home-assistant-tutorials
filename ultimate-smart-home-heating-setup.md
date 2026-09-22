# The Ultimate Smart Home Heating Setup in Home Assistant

**Support my work:** https://buymeacoffee.com/marktiddy

A fully automated smart heating setup in Home Assistant using per-room schedules, geofencing, external temperature sensors for your TRVs, and automatic summer/winter switching — all at no cost.

---

## What This Guide Achieves

- **Individual schedules** for each radiator valve (TRV) and your wireless thermostat
- **Geofencing** so you're not heating an empty home
- **Automatic summer/winter switching** using an outdoor temperature sensor — no more manually turning the heating off in summer and back on in winter
- **More accurate temperatures** by using separate temperature sensors instead of the sensor built into each TRV
- **Optional boiler control** for setups where the boiler is driven by a relay (e.g. an Aqara T2) or where your TRVs can't call for heat

---

## My Equipment

This is my actual setup, but the guide works with equivalents:

- **Boiler:** Viessmann with WiFi (exposed to Home Assistant). If yours isn't smart, something like an **Aqara T2 relay** can do the same job.
- **Smart thermostat:** Habi Smart Thermostat (boiler box + wireless thermostat)
- **TRVs:** 3 × Habi TRVs on the upstairs radiators, connected via the Habi app and exposed to Home Assistant through **Matter**
- **Temperature sensors:** An Aqara temperature sensor, temperature data from HomePod Minis synced into Home Assistant, and a SwitchBot outdoor meter

> If your TRVs can't call for heat on their own, jump to [Optional: Boiler / Relay Control](#optional-boiler--relay-control).

---

## 1. Create Your Room Schedules

For each room you want to control, create a **Schedule** helper:

1. Go to **Settings → Devices & Services → Helpers**
2. Click **Create Helper**
3. Choose the **Schedule** type
4. Draw your heating schedule across the days and times
5. In each slot, add **additional data** of `temp:` with the desired temperature

Repeat this for every room. In my case that's **bathroom, bedroom, spare room, office and downstairs**.

---

## 2. Create Improved Thermostats with External Sensors

TRVs usually have inaccurate temperature readings because their sensor sits right next to the source of heat. We'll fix that using the **Better Thermostat** integration, which handles all the clever offsetting for us.

> Only do this for your TRVs — your main wireless thermostat is usually accurate enough.

1. Install **Better Thermostat** via the **Home Assistant Community Store (HACS)** — make sure HACS is set up first
2. Go to **Settings → Devices & Services → Add Integration** and find **Better Thermostat**
3. Give it a name
4. Select the **real thermostat** (your TRV)
5. Select the **temperature sensor** you want it to use (your external sensor)
6. Optionally set:
   - An **outdoor meter**
   - A **weather entity**
   - The **outdoor temperature** at which the thermostat should turn off
   - A **tolerance** to stop the thermostat constantly cycling on and off
7. Hit **Save** and repeat for each TRV

---

## Before You Automate — Two Things to Note

**1. Checking whether you should be heating**

I check my boiler's *mode* to decide whether heating should run at all. If your boiler isn't WiFi-connected, create a **Toggle (boolean) helper** instead (**Settings → Devices & Services → Helpers → Create Helper**) and check whether that's on. This is what we later automate to replace turning the heating off in summer and back on in winter.

**2. Checking whether anyone is home**

If everyone in your home uses Home Assistant, use Home Assistant's presence directly. I instead use a **switch that turns off when everyone leaves and on when the first person arrives** — this lets people who use the Apple Home app (not Home Assistant) still count towards presence.

---

## 3. Create a "Set Temperature" Automation Per Room

Go to **Settings → Automations & Scenes → Create Automation**. Create one automation per schedule (I name them e.g. **Set Living Room Temperature**).

- **When (Trigger):** *State or attribute changed* → choose your climate schedule. This runs when a new slot begins.
- **And If (Conditions):**
  - Check whether you should be heating (boiler mode, or your boolean helper)
  - Check whether someone is home
- **Then Do (Actions):** Set the **target temperature** of the real thermostat:
  - Toggle on **Target Temperature** and set it to the state of your schedule
  - Set the **HVAC mode** to **Heat**

Example target temperature template (bedroom):

```jinja
{{ state_attr('schedule.bedroom_climate_schedule', 'temp')|float(0) }}
```

The `|float(0)` makes sure the value is formatted correctly.

Repeat this for every schedule.

> With TRVs that can call for heat, setting the target temperature and HVAC mode is all you need to turn the boiler on. If yours can't, see [Optional: Boiler / Relay Control](#optional-boiler--relay-control).

---

## 4. Geofencing — "Everyone Has Left"

Create an automation to drop the heating when the house is empty:

- **When (Trigger):** The last person leaves (or, in my case, my virtual presence switch turns **off**)
- **Then Do (Actions):** Set each thermostat's target temperature to your **freeze protection** temperature

Because the per-room schedules check whether someone is home, they won't override this while everyone is away.

---

## 5. Geofencing — "Someone Arrives"

Create an automation to restore the heating when someone gets home:

- **When (Trigger):** Someone arrives home (or my virtual presence switch turns **on**)
- **Then Do (Actions):** For each thermostat, set the **HVAC mode** and set the target temperature from the matching schedule, so the temperature jumps to whatever the current schedule slot should be.

> Optional: Add an **And If** condition to check you should be heating before restoring temperatures.

---

## 6. Automatic Winter Switching — "Cold Outside"

Create an automation called **Cold Outside**:

- **When (Trigger):** Your outdoor meter drops **below 10°C for 12 hours** (adjust to taste)
- **Then Do (Actions):** Set your boiler mode to **auto** (or toggle your "should we be heating" helper on)

> I also adjust one extra thermostat here for my bathroom electric underfloor heating — you can ignore that.

---

## 7. Automatic Summer Switching — "Warm Outside – Boiler Off"

Create an automation called **Warm Outside – Boiler Off**:

- **When (Trigger):** Your outdoor meter is **above 18°C for 8 hours**
- **Then Do (Actions):** Switch your boiler mode to **off** (or toggle your "should we be heating" helper off)

Together, steps 6 and 7 remove the need to ever manually switch your heating between summer and winter.

---

## Optional: Boiler / Relay Control

Only needed if a relay (e.g. an Aqara T2) drives your boiler, **or** your TRVs can't call for heat themselves.

Create one more automation called **Boiler Control**:

- **When (Trigger):** The **current action** (`hvac_action`) of any of your thermostats changes
- **And If:** No additional check
- **Then Do (Actions):** Choose **Choose between 2 options**:
  - **Option 1** — condition of **Template renders a value equal to true**, using the template below to check whether anything is calling for heat. If true, turn **on** your relay switch.
  - **Default** — turn **off** your relay switch.

Template (list your own climate entities):

```jinja
{{ expand('climate.bedroom_thermostat',
          'climate.office_thermostat',
          'climate.spare_room_thermostat',
          'climate.1527_0001_010_ct25040201')
   | selectattr('attributes.hvac_action', 'eq', 'heating')
   | list | count > 0 }}
```

This checks whether any thermostat in your house is currently calling for heat, and turns the boiler relay on or off accordingly.

Save it, and you're done.

---

## Wrap Up

That's the complete setup: per-room schedules, geofencing, external temperature sensors for accurate TRV readings, automatic summer/winter switching, and optional relay-based boiler control — all at no cost.

If you found this useful, buy me a beer! ☕

**Support my work:** https://buymeacoffee.com/marktiddy
📺 YouTube: https://youtube.com/MarksTechVlogs
