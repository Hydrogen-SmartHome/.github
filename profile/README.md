<div align="center">

<a href="https://github.com/Hydrogen-SmartHome/hydrogen-home"><img width="900" src="assets/banner.svg" alt="Hydrogen"></a>

**A local-first smart home platform you run on your own hardware.**

[![hydrogen-home build](https://img.shields.io/github/actions/workflow/status/Hydrogen-SmartHome/hydrogen-home/ci.yml?branch=main&style=flat&label=hydrogen-home&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home/actions/workflows/ci.yml)
[![Add-ons build](https://img.shields.io/github/actions/workflow/status/Hydrogen-SmartHome/hydrogen-addons/publish.yml?branch=main&style=flat&label=add-ons&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-addons/actions/workflows/publish.yml)
[![Last commit](https://img.shields.io/github/last-commit/Hydrogen-SmartHome/hydrogen-home?style=flat&color=0046ff&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home/commits/main)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-ff9a1f?style=flat&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home#license)

<a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/getting-started.md"><img height="52" src="assets/button-start.svg" alt="Get started"></a>
<a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs"><img height="52" src="assets/button-docs.svg" alt="Documentation"></a>
<a href="https://github.com/Hydrogen-SmartHome/hydrogen-addons"><img height="52" src="assets/button-addons.svg" alt="Add-ons"></a>

</div>

Hydrogen brings your devices into one dashboard. Check which windows are open, turn off a room's lights, or set up an automation to light the hallway when motion is detected.

The Rust server, web interface, and MQTT broker ship in one binary. The Docker image can be built for the Raspberry Pi 4 and Zero 2 W.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-dashboard-dark.svg"><img height="36" src="assets/heading-dashboard-light.svg" alt="Dashboard"></picture></h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/home-dark.png">
  <img src="assets/home-light.png" alt="The Hydrogen dashboard with the rooms of the demo home">
</picture>

| Light controls | Automation editor |
| --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/light-dark.png"><img src="assets/light-light.png" alt="Brightness and color temperature of a ceiling light"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="assets/automation-dark.png"><img src="assets/automation-light.png" alt="An automation that sends a reminder when a window stays open"></picture> |

Use **Edit** on Home to move rooms and favorite devices directly on the dashboard. Press <kbd>Ctrl</kbd> <kbd>K</kbd> (<kbd>Cmd</kbd> <kbd>K</kbd> on a Mac) to find a device or room from anywhere. Adding `?kiosk` to the address opens the wall panel view for a tablet.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-demo-dark.svg"><img height="36" src="assets/heading-demo-light.svg" alt="Try the demo home"></picture></h2>

The screenshots above show the demo home, a set of virtual rooms and devices you can explore before connecting your own. With Git, stable Rust, Node.js 22 and pnpm installed:

```sh
git clone https://github.com/Hydrogen-SmartHome/hydrogen-home.git
cd hydrogen-home
(cd web && pnpm install --frozen-lockfile && pnpm build)
cargo run --release -- --data ./demo-data --demo --bind 127.0.0.1:8123 --mqtt-bind 127.0.0.1:1883
```

Then open http://localhost:8123 and create the first account. To set up a real home or use Docker, follow the [getting started guide](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/getting-started.md).

> [!NOTE]
> Hydrogen is at version 0.1.0 and has no prebuilt downloads yet, so the first build compiles everything from source.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img width="100%" src="assets/divider-light.svg" alt=""></picture>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-connect-dark.svg"><img height="36" src="assets/heading-connect-light.svg" alt="Connect your home"></picture></h2>

| Device or service | Connects through | What you get |
| --- | --- | --- |
| Shelly, WLED, Elgato lights | Built-in network discovery | Devices found on your local network |
| Zigbee2MQTT, Tasmota, ESPHome | Built-in MQTT discovery | Devices that announce themselves to the broker |
| [Apple Home and Siri](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/homekit) | Add-on | Selected Hydrogen accessories on your iPhone |
| [Home Assistant](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/homeassistant) | Add-on | Rooms, device states and controls from an existing setup |
| [Bambu Lab](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/bambulab) | Add-on | Print progress, time remaining and temperatures |
| [Jellyfin](https://github.com/Hydrogen-SmartHome/hydrogen-addons/blob/main/shared/README.md#jellyfin) | Add-on | Remote playback controls |
| [Audiobookshelf](https://github.com/Hydrogen-SmartHome/hydrogen-addons/blob/main/shared/README.md#audiobookshelf) | Add-on | Latest unfinished audiobook and listening progress |
| [PS4, Wii U and Samsung TV](https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/docs/remotes.md) | Add-ons | Game status and living room controls |
| [Sigenergy](https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/docs/sigenergy.md) | Native add-on | Solar production, grid flow and battery charge |
| [COSORI](https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/docs/vesync.md) | VeSync | Cooking timers and ready alerts |

Install add-ons from the dashboard under **Settings > Add-ons > Browse**.

<details>
<summary><strong>Explore automation examples, architecture, memory targets and SDKs</strong></summary>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-automations-dark.svg"><img height="36" src="assets/heading-automations-light.svg" alt="Automations"></picture></h2>

Build an automation in the visual editor or write it as JSON. Both edit the same automation, so you can switch between them at any time. This one lights the hallway after sunset and turns the light off five minutes after the last motion:

```json
{
  "name": "Hallway motion light",
  "mode": "restart",
  "triggers": [{"type": "state", "entity_id": "binary_sensor.hallway_motion", "to": "on"}],
  "conditions": [{"type": "sun", "after": "sunset", "before": "sunrise"}],
  "actions": [
    {"type": "call", "domain": "light", "service": "turn_on", "target": {"entity_id": "light.hallway"}, "data": {"brightness_pct": 40}},
    {"type": "wait", "entity_id": "binary_sensor.hallway_motion", "state": "off", "for_s": 300, "timeout_s": 3600},
    {"type": "call", "domain": "light", "service": "turn_off", "target": {"entity_id": "light.hallway"}}
  ]
}
```

<details>
<summary>Triggers, conditions and actions</summary>

| Part | Types |
| --- | --- |
| Triggers | `state`, `time`, `cron`, `sun`, `webhook`, `event` |
| Conditions | `state`, `numeric`, `time`, `sun`, `presence`, combined with `and`, `or`, `not` |
| Actions | `call`, `delay`, `wait`, `notify`, `scene`, `condition`, `lua` |

All fields are in the [automation reference](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/automations.md).

</details>

<details>
<summary>A Lua action</summary>

Scripts run in a Lua 5.4 sandbox without access to files or the operating system. Each run is capped at 8 MB and 0.5 seconds.

```lua
local t = h2.state("sensor.living_room_temperature")
if t > 24 and h2.changed_ago("binary_sensor.window") > 600 then
  h2.call("cover.close", {entity_id = "cover.living_room_blinds"})
  h2.notify("Closing the blinds, it's " .. t .. " degrees", "Climate")
end
```

</details>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img width="100%" src="assets/divider-light.svg" alt=""></picture>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-architecture-dark.svg"><img height="36" src="assets/heading-architecture-light.svg" alt="How it fits together"></picture></h2>

SDK integrations run as separate processes, so one that crashes can't take the server down.

```mermaid
flowchart LR
    lan["Shelly, WLED, Elgato"] --> lanint["lan"]
    mq["Zigbee2MQTT, Tasmota, ESPHome"] --> disc["mqtt-discovery"]
    svc["Home Assistant, Bambu Lab, Jellyfin, Audiobookshelf"] --> addons["Add-ons"]

    subgraph server["hydrogen"]
        broker["MQTT broker"] <--> state["State engine"]
        state <--> auto["Automations"]
        state --> db[("SQLite")]
        state <--> api["REST and WebSocket API"]
    end

    lanint <--> broker
    disc <--> broker
    addons <--> broker
    api <--> ui["Dashboard"]
    api <--> homekit["Apple Home add-on"]

    classDef core fill:#0046ff,stroke:#14006e,color:#ffffff
    classDef sun fill:#ffb020,stroke:#c46a00,color:#1a0050
    style server fill:none,stroke:#0046ff
    class broker,state,auto,api,db core
    class ui,homekit sun
```

Sensor history stays on your server too: raw values for 7 days, 5-minute averages for 90 days, and hourly averages with no time limit.

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-footprint-dark.svg"><img height="36" src="assets/heading-footprint-light.svg" alt="Footprint"></picture></h2>

| | Measured | CI limit |
| --- | ---: | ---: |
| Idle memory, server | 10.5 MB | 50 MB |
| Idle memory, server and MQTT discovery | 16.5 MB | |
| Start to first response | 83 ms | |
| Initial JavaScript, gzipped | 90.7 KB | 150 KB |

<sub>Demo home on an x86_64 GitHub runner, from the <a href="https://github.com/Hydrogen-SmartHome/hydrogen-home/actions/runs/50017871056">CI run of 17 December 2026</a>. The build fails when a limit is exceeded. Run <a href="https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/scripts/bench.sh"><code>scripts/bench.sh</code></a> to measure your own machine.</sub>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-build-dark.svg"><img height="36" src="assets/heading-build-light.svg" alt="Build on it"></picture></h2>

An integration announces its devices and answers commands. With the [Python SDK](https://github.com/Hydrogen-SmartHome/hydrogen-home/tree/main/sdk/python), a virtual smart plug looks like this:

```python
from hydrogen_sdk import Device, Entity, Integration

h2 = Integration.from_env("py-plug")


@h2.on_command
def handle(cmd):
    if cmd.service not in ("turn_on", "turn_off"):
        raise ValueError(f"unsupported service {cmd.service}")
    h2.set_state("plug", "on" if cmd.service == "turn_on" else "off")


h2.announce(Device("py-plug-1", "Python Plug", suggested_area="Office"),
            [Entity("plug", "switch", "Python Plug", device_class="outlet")])
h2.set_state("plug", "off")
h2.run_forever()
```

| To build | Use |
| --- | --- |
| A device integration | [Rust SDK](https://github.com/Hydrogen-SmartHome/hydrogen-home/tree/main/sdk/rust), [Python SDK](https://github.com/Hydrogen-SmartHome/hydrogen-home/tree/main/sdk/python) or the [MQTT protocol](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/protocol.md) directly |
| A script or your own dashboard | REST, described by the [OpenAPI file](https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/docs/openapi.json), and the [WebSocket API](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/websocket.md) for live changes |
| An installable add-on | The [add-on template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template) |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg"><img width="100%" src="assets/divider-light.svg" alt=""></picture>

</details>

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-projects-dark.svg"><img height="36" src="assets/heading-projects-light.svg" alt="Explore the projects"></picture></h2>

| Repository | What you'll find |
| --- | --- |
| [hydrogen-home](https://github.com/Hydrogen-SmartHome/hydrogen-home) | Server, dashboard, and integration SDKs for Rust and Python |
| [hydrogen-docs](https://github.com/Hydrogen-SmartHome/hydrogen-docs) | Setup guides, automation examples, and API references |
| [hydrogen-addons](https://github.com/Hydrogen-SmartHome/hydrogen-addons) | Official add-ons and instructions for contributing a package |
| [hydrogen-addon-template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template) | A working Python example with settings fields and tests |

<h2><picture><source media="(prefers-color-scheme: dark)" srcset="assets/heading-contribute-dark.svg"><img height="36" src="assets/heading-contribute-light.svg" alt="Contribute"></picture></h2>

Building an integration? [Start from the template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template/generate) and follow the [developer guide](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/development.md). For bugs or feature requests, open an issue in the repository that owns the feature.

<div align="center">
  <br>
  <img src="https://raw.githubusercontent.com/Hydrogen-SmartHome/hydrogen-home/main/web/static/assets/hydrogen-180.png" width="56" alt="Hydrogen logo">
  <br>
  <sub><a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/getting-started.md">Getting started</a> | <a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/addons.md">Add-ons</a> | <a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/operations.md">Backup and troubleshooting</a> | Apache-2.0</sub>
</div>

<img width="100%" src="assets/footer.svg" alt="">
