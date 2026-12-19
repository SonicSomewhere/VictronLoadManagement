# Cerbo GX — Single-phase dynamic load management for two Victron EV chargers

A modified Node-RED flow for your setup:

- **Single-phase supply, hard limit 52 A**
- **Victron Cerbo GX** running Node-RED
- **VM-3P75CT grid meter** at the main intake (read via D-Bus, no Modbus register mapping needed)
- **Two Victron EV chargers** (D-Bus services `/40` and `/41`)

Based on [michaelradhuber/CerboGxDynamicLoadManagement](https://github.com/michaelradhuber/CerboGxDynamicLoadManagement),
adapted for single-phase operation, the VM-3P75CT, and two chargers sharing one power budget.

## File

- `cerbo-gx-single-phase-ev-load-management.json` — import this into Node-RED (Menu → Import).

## How it works (plain English)

1. The grid meter's L1 current is read via D-Bus every ~5 s. This is the **total** current drawn from
   the grid: house + both EV chargers. The meter **must** be installed at the main intake so it sees everything.
2. A control function runs every 2 s:
   - `headroom = 52 A − grid current` (spare capacity right now)
   - If headroom is outside the **6–10 A hysteresis band**, it computes the combined EV current that
     brings headroom back to the **8 A reserve**:
     `allowedTotalEV = currentEV + headroom − 8 A`
   - The combined current is **split between the chargers**: half each when both have a cable connected,
     everything to one charger when only one is connected (or when there is too little for two minimum currents).
   - Each charger is capped at its hardware maximum (32 A).
3. Result: total grid import settles at **44 A (52 − 8)**, leaving an 8 A buffer for short-term house load
   changes. The hysteresis band prevents continuous readjustment.
4. **Pauses charging** (both chargers stopped) when:
   - grid voltage drops below 210 V,
   - there is not enough headroom for a safe minimum charge current,
   - the physical stop button is activated,
   - charging is switched off via HTTP.
   Charging resumes automatically when conditions allow.
5. **Fallback safety**: if no fresh grid measurement arrives for more than 15 s, charging is **stopped**
   (not just capped) until readings resume. This is deliberate: with a 52 A supply, a fixed current cap
   cannot guarantee the limit if house load is high. Resumes automatically when data is fresh again.

## After import — please configure these

1. **Grid meter device**: in the two `Grid meter ...` input nodes, open the node and select your
   **VM-3P75CT** in the *Device* dropdown. The flow contains a placeholder instance
   (`com.victronenergy.grid/XXX`) that must be replaced. You can find the instance number in the Cerbo GX
   web UI (device list) or with `dbus-spy`.
2. **EV charger instances**: the flow assumes the first charger is `com.victronenergy.evcharger/40` and the
   second `/41`. Verify both in the *Device* dropdown of each node and correct if your instances differ.
3. **Physical stop button** (optional): the flow assumes digital input `com.victronenergy.digitalinput/1`
   with state `6 = open` (stop) and `7 = closed` (release), same as the original flow. Adjust the device or
   delete the node if you don't use a stop button.
4. **Voltage monitoring**: if your VM-3P75CT does not provide a voltage reading on D-Bus, set the global
   `voltageMonitorEnabled` to `false` in the node *Init: global settings and state* (or delete the
   `Grid meter L1 voltage` input node and set the flag to false). The undervoltage pause is then disabled.

## Settings

All in the change node **Init: global settings and state**:

| Global variable | Default | Meaning |
|---|---|---|
| `siteMaxAmps` | 52 | Site supply limit (A) |
| `reserveAmps` | 8 | Target headroom kept free (A) |
| `bandLowAmps` / `bandHighAmps` | 6 / 10 | Hysteresis band (A) |
| `chargerMaxAmps` | 32 | Per-charger hardware maximum (A) |
| `minChargerAmps` | 6 | Minimum current per charger before pausing (A) |
| `underVoltageLimit` | 210 | Pause below this voltage (V) |
| `voltageMonitorEnabled` | true | Set false if no voltage reading available |

On startup the flow sets both chargers to **Manual mode**, **Stop**, and **MaxCurrent = 32 A**.

## HTTP API

- `POST /EVCharger` with body `{ "EVCharger": "on" }` — request charging to start
- `POST /EVCharger` with body `{ "EVCharger": "off" }` — stop charging
- `GET /EVChargerStatus` — status JSON:

```json
{
  "chargingRequested": true,
  "pausing": false,
  "gridFallback": false,
  "gridAmps": 44.2,
  "gridVoltage": 231.1,
  "siteMaxAmps": 52,
  "ev1": { "cableConnected": true, "setAmps": 12, "actualAmps": 12.1, "energyKwh": 3.4 },
  "ev2": { "cableConnected": true, "setAmps": 12, "actualAmps": 11.9, "energyKwh": 2.1 }
}
```

Example:

```bash
curl -X POST http://<cerbo-ip>:1880/EVCharger -H "Content-Type: application/json" -d '{"EVCharger":"on"}'
curl http://<cerbo-ip>:1880/EVChargerStatus
```

## What changed compared to the original flow

- Grid meter: Janitza UMG604 Modbus TCP → **VM-3P75CT via D-Bus** (`/Ac/L1/Current`, `/Ac/L1/Voltage`)
- **Single phase**: L1 only instead of max of three phases
- **Two EV chargers** sharing one power budget, with automatic splitting and per-charger minimums
  (the original controlled only one charger)
- Site limit 52 A instead of 35 A; per-charger cap 32 A instead of the site limit
- Fallback on stale grid data **stops charging** instead of capping at 16 A (safer for a 52 A supply)
- Low-headroom pause with clean resume hysteresis (prevents start/stop oscillation)
- Per-charger energy reading via `/Ac/Energy/Forward` — the external MID energy meter is no longer needed
- THD check dropped (not provided by the VM-3P75CT); undervoltage check kept
- Fixed a bug in the original undervoltage check (it tested payload index 3 and skipped index 2)

## Verification

The control function was tested with a simulated house + two chargers across 11 scenarios, including a
300-tick randomized load profile: grid import never exceeded 52 A. Test harness and flow generator are
available on request.

## Safety

- Dynamic load management is **not** a substitute for hardware over-current protection. Have a qualified
  person verify breaker/feeder ratings and coordination with this algorithm.
- `reserveAmps` (8 A) absorbs short-term fluctuations, but the control loop reacts within seconds — brief
  peaks above 52 A are possible during fast load changes. Size protection accordingly.
- Test under supervision before unattended operation.
