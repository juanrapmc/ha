# Spec 1 — Kitchen Dashboard

## Target Device
Samsung Tab A9+ (1920×1200), landscape orientation, wall-mounted.

## Dashboard Type
**Standalone** — accessible at its own URL (`/kitchen-dashboard`), pinned to tablet as a permanent panel.

---

## Layout

```
┌──────────────────────────────────────────────────────────┐
│  ☀️ 23°C Sunny          │ 🔓 Front door unlocked         │  ← Weather + Notifications
│                          │ 🚪 Front door open             │
│                          │ ❄️ Fridge door open           │
│                          │ 🌡️ Kitchen temp: 34°C (HIGH)  │
├──────────────────────────────────────────────────────────┤
│                                                          │
│   ┌──────────────┐      ┌─────────────────┐              │
│   │  Kitchen      │      │  Living Room    │              │  ← Light cards
│   │  💡 ON/OFF    │      │  💡 ON/OFF      │              │
│   └──────────────┘      └─────────────────┘              │
│                                                          │
│   🤖 Robot Vacuum                                        │
│   Status: Cleaning    Batt: 78%    [▶ Start] [🏠 Dock]   │  ← Vacuum card
│                                                          │
│   📋 Other Rooms  → (popup overlay)                      │  ← Popup trigger
│                                                          │
├──────────────────────────────────────────────────────────┤
│   ┌──────────────────────────────────────────────────┐   │
│   │              DEFAULT STATE                       │   │
│   │   🚆 Next train: 8:42 AM (in 4 min)             │   │  ← Transport (default)
│   │   🚌 Next bus:   9:15 AM (in 37 min)            │   │
│   │                                                  │   │
│   ├──────────────────────────────────────────────────┤   │
│   │           DOORBELL PRESSED (swaps)               │   │
│   │                                                  │   │
│   │   📷 [CAMERA LIVE FEED]                         │   │  ← Doorbell (triggered)
│   │                                                  │   │
│   │   [🔓 Open Door] (confirm)  [🔒 Lock Door]      │   │
│   │                                          [✕]     │   │
│   └──────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────┘
```

---

## Sections Detail

### 1. Weather Bar (always visible)
- **Card:** `weather-forecast` (HA built-in)
- **Entity:** `weather.home`
- Shows current temp, condition icon, and daily forecast inline

### 2. Notification Area (conditional)
Each alert is a `conditional` card — only rendered when its trigger state is active.

| Alert | Trigger | Icon |
|-------|---------|------|
| Front door unlocked | `lock.front_door` state = `unlocked` | 🔓 |
| Front door open | `binary_sensor.front_door` state = `on` | 🚪 |
| Fridge door open | `binary_sensor.fridge_door` state = `on` | ❄️ |
| Temp too low | `sensor.kitchen_temperature` < 16°C | 🥶 |
| Temp too high | `sensor.kitchen_temperature` > 30°C | 🥵 |

### 3. Kitchen + Living Room Lights
- **Cards:** `mushroom-light-card` (2 side-by-side via `horizontal-stack`)
- Tap toggles on/off, hold for brightness/color

### 4. Robot Vacuum
- **Card:** `mushroom-vacuum-card`
- Shows status, battery, start/stop/dock buttons

### 5. Other Rooms (popup)
- **Trigger:** `mushroom-template-card` button labeled "Other Rooms"
- **Popup:** via `browser_mod` — opens a fullscreen overlay with mushroom light cards for:
  - Bedroom
  - Bathroom
  - Hallway
  - Office

### 6. Bottom Panel — State Switch
Uses `custom:state-switch` keyed to `binary_sensor.doorbell_visitor`.

| State | Shows |
|-------|-------|
| `off` (default) | **Transport times** — placeholder for future transit integration |
| `on` (doorbell pressed) | **Doorbell card** — camera feed + action buttons |

#### Doorbell Card
- **Camera:** `picture-entity` streaming from `camera.doorbell` (Reolink PoE)
- **Open Door:** `mushroom-template-card` button → `browser_mod` `more-info` confirmation → calls `lock.unlock` on `lock.front_door`
- **Lock Door:** Calls `lock.lock` on `lock.front_door`
- **Dismiss:** Sets an `input_boolean.doorbell_active` to `off` via `browser_mod` to hide the card

#### Transport Card (placeholder)
- Two rows showing next departure times
- Entities to be configured later (GTFS / REST sensor / Transit integration)

---

## Dependencies

### HACS Frontend (must be installed via HACS)
| Component | Purpose |
|-----------|---------|
| `mushroom` | Minimal tile cards (light, vacuum, template) |
| `browser_mod` | Popups, overlays, confirmation dialogs |
| `layout-card` | Grid/flex layout control |
| `state-switch` | Toggle between doorbell/transport views |

### HA Integrations (core)
| Integration | Purpose |
|-------------|---------|
| `weather` | Weather data (built-in, e.g. Met.no, OpenWeatherMap) |
| `reolink` | Doorbell camera + doorbell press sensor (built-in) |
| Lock integration | Front door smart lock |
| Vacuum integration | Robot vacuum (Roborock, Roomba, etc.) |

### Helper Entities to Create
| Entity | Type | Purpose |
|--------|------|---------|
| `input_boolean.doorbell_active` | Input Boolean | Holds doorbell popup state (can be dismissed) |

---

## File Structure

```
terra-ha/
├── spec1.md                  ← This document
├── configuration.yaml        ← Main HA config + dashboard registration
├── dashboards/
│   └── kitchen.yaml          ← Kitchen dashboard Lovelace YAML
├── packages/                 ← (future: entity definitions, automations)
└── www/                      ← (future: custom images/resources)
```

---

## Placeholder Entity Map

Replace these with your actual entity IDs after setup.

| Placeholder | Expected Entity Type | Description |
|-------------|---------------------|-------------|
| `weather.home` | `weather` | Local weather |
| `light.kitchen` | `light` | Kitchen lights group |
| `light.living_room` | `light` | Living room lights group |
| `light.bedroom` | `light` | Bedroom lights |
| `light.bathroom` | `light` | Bathroom lights |
| `light.hallway` | `light` | Hallway lights |
| `light.office` | `light` | Office lights |
| `vacuum.roborock` | `vacuum` | Robot vacuum |
| `lock.front_door` | `lock` | Front door smart lock |
| `binary_sensor.front_door` | `binary_sensor` | Door open/close sensor |
| `binary_sensor.fridge_door` | `binary_sensor` | Fridge door sensor |
| `sensor.kitchen_temperature` | `sensor` | Kitchen temp sensor |
| `camera.doorbell` | `camera` | Reolink PoE doorbell camera |
| `binary_sensor.doorbell_visitor` | `binary_sensor` | Reolink visitor detection |
| `input_boolean.doorbell_active` | `input_boolean` | Doorbell popup dismiss toggle |

---

## Future
- Transit integration (GTFS, REST, or Transit API)
- Auto-dismiss doorbell after N seconds
- Swipe-to-dismiss on notifications
