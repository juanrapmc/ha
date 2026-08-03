# Spec 1 — Kitchen Dashboard

## Target Device
Samsung Tab A9+ (1920×1200), landscape orientation, wall-mounted.
Use **Fully Kiosk Browser** (Play Store) configured to load the kitchen dashboard URL and keep the screen awake.

## Dashboard Type
**Standalone** — accessible at its own URL (`/kitchen-dashboard`), pinned to tablet as a permanent panel.

## Deployment
These config files must be placed inside your Home Assistant config directory:

```
<ha-config-dir>/
├── configuration.yaml        # Merge or replace with this project's
├── dashboards/
│   └── kitchen.yaml          # Copy from this project
```

Easiest method: symlink or copy from this repo into the HA config dir.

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

### 6. Bottom Panel — Conditional Swap
Uses two native `conditional` cards stacked (no extra dependency).

| Condition | Shows |
|-----------|-------|
| `binary_sensor.doorbell_display_active` = `off` (default) | **Transport times** — placeholder for future transit integration |
| `binary_sensor.doorbell_display_active` = `on` (doorbell pressed) | **Doorbell card** — camera feed + action buttons |

#### Doorbell Card
- **Camera:** `picture-entity` streaming from `camera.doorbell` (Reolink PoE)
- **Open Door:** `mushroom-template-card` button → `browser_mod` `more-info` confirmation → calls `lock.unlock` on `lock.front_door`
- **Lock Door:** Calls `lock.lock` on `lock.front_door`
- **Dismiss:** Sets an `input_boolean.doorbell_active` to `off` via `browser_mod` to hide the card

#### Transport Card (placeholder)
- Two rows showing next departure times
- Entities to be configured later (GTFS / REST sensor / Transit integration)

---

## Prerequisites

### 1. Home Assistant Instance
A running Home Assistant installation (HAOS, Container, or Supervised) with network access to:
- Reolink PoE doorbell (for camera + visitor detection)
- Robot vacuum
- Smart locks and door sensors
- Light entities in all rooms

### 2. HACS (Home Assistant Community Store)
Required to install the custom Lovelace cards below.

**Install HACS** if not already present:
1. SSH into your HA instance or use the Terminal add-on
2. Run the install script:
   ```
   wget -O - https://get.hacs.xyz | bash -
   ```
3. Restart Home Assistant
4. Go to **Settings → Devices & Services → Add Integration** → search for "HACS"
5. Complete the setup flow (requires a GitHub account to link)

### 3. Install HACS Frontend Components
In HACS → **Frontend** → click **+ Explore & Download Repositories**, then search and install each:

| Component | HACS Search | Purpose |
|-----------|-------------|---------|
| **Mushroom** | `mushroom` | Minimal tile cards (light, vacuum, template) |
| **Browser Mod** | `browser mod` | Popups, overlays, confirmation dialogs |
| **Layout Card** | `layout-card` | Grid/flex layout control |
After installing all three, do a **hard refresh** (Ctrl+Shift+R) on the tablet browser.

### 4. Browser Mod Registration
On the target tablet:
1. Open Home Assistant in the browser (Fully Kiosk Browser recommended for tablets)
2. Navigate to the kitchen dashboard
3. The tablet will auto-register with Browser Mod — verify in **Developer Tools → States** by searching for `sensor.browser_mod_*`

---

## Dependencies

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
