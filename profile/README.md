<div align="center">

<a href="https://github.com/Hydrogen-SmartHome/hydrogen-home"><img width="860" src="https://art.maximjsx.com/api/banner?title=Hydrogen&scene=dunes&align=left&font=poppins&style=flat&colors=ffffff,ffc24a&background=1400a0,0046ff,ff9a1f" alt="Hydrogen"></a>

**A local-first smart home platform you run on your own hardware.**

[![hydrogen-home build](https://img.shields.io/github/actions/workflow/status/Hydrogen-SmartHome/hydrogen-home/ci.yml?branch=main&style=flat&label=hydrogen-home&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home/actions/workflows/ci.yml)
[![Add-ons build](https://img.shields.io/github/actions/workflow/status/Hydrogen-SmartHome/hydrogen-addons/publish.yml?branch=main&style=flat&label=add-ons&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-addons/actions/workflows/publish.yml)
[![Last commit](https://img.shields.io/github/last-commit/Hydrogen-SmartHome/hydrogen-home?style=flat&color=0046ff&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home/commits/main)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-ff9a1f?style=flat&labelColor=14006e)](https://github.com/Hydrogen-SmartHome/hydrogen-home#license)

<a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/getting-started.md"><img height="52" src="https://art.maximjsx.com/api/button?text=Get%20started&color=0046ff&icon=rocket" alt="Get started"></a>
<a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs"><img height="52" src="https://art.maximjsx.com/api/button?text=Documentation&color=ffb020&look=dark&icon=docs" alt="Documentation"></a>
<a href="https://github.com/Hydrogen-SmartHome/hydrogen-addons"><img height="52" src="https://art.maximjsx.com/api/button?text=Add-ons&color=ffb020&look=dark&icon=box" alt="Add-ons"></a>

</div>

Hydrogen brings your devices into one dashboard. Check which windows are open, turn off a room's lights, or set up an automation to light the hallway when motion is detected.

The Rust server, web interface, and MQTT broker ship in one binary. CI fails the build if the idle server uses more than 50 MB of memory, and the Docker image can be built for the Raspberry Pi 4 and Zero 2 W.

## Try the demo home

Explore the dashboard with virtual rooms and devices before connecting your own. With Docker installed:

```sh
docker build -t hydrogen https://github.com/Hydrogen-SmartHome/hydrogen-home.git
docker run --rm -p 8123:8123 hydrogen --demo
```

Then open http://localhost:8123 and create the first account. To build without Docker or set up a real home, follow the [getting started guide](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/getting-started.md).

> [!NOTE]
> Hydrogen is at version 0.1.0 and has no prebuilt downloads yet, so the first build compiles everything from source.

## Connect your home

| Device or service | Connects through | What you get |
| --- | --- | --- |
| Shelly, WLED, Elgato lights | Built-in network discovery | Devices found on your local network |
| Zigbee2MQTT, Tasmota, ESPHome | Built-in MQTT discovery | Devices that announce themselves to the broker |
| [Apple Home and Siri](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/homekit) | Add-on | Selected Hydrogen accessories on your iPhone |
| [Home Assistant](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/homeassistant) | Add-on | Rooms, device states and controls from an existing setup |
| [Bambu Lab](https://github.com/Hydrogen-SmartHome/hydrogen-addons/tree/main/addons/bambulab) | Add-on | Print progress, time remaining and temperatures |
| [Jellyfin](https://github.com/Hydrogen-SmartHome/hydrogen-addons/blob/main/shared/README.md#jellyfin) | Add-on | Remote playback controls |
| [Audiobookshelf](https://github.com/Hydrogen-SmartHome/hydrogen-addons/blob/main/shared/README.md#audiobookshelf) | Add-on | Latest unfinished audiobook and listening progress |

Install add-ons from the dashboard under **Settings > Add-on marketplace**.

## How it fits together

Integrations run as separate processes, so one that crashes can't take the server down.

```mermaid
flowchart LR
    lan["Shelly, WLED, Elgato"] --> lanint["lan"]
    mq["Zigbee2MQTT, Tasmota, ESPHome"] --> disc["mqtt-discovery"]
    svc["Home Assistant, Bambu Lab, Jellyfin, Audiobookshelf"] --> addons["Add-ons"]

    subgraph server["hydrogen"]
        broker["MQTT broker"] <--> state["State engine"]
        state <--> auto["Automations"]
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
    class broker,state,auto,api core
    class ui,homekit sun
```

## Explore the projects

| Repository | What you'll find |
| --- | --- |
| [hydrogen-home](https://github.com/Hydrogen-SmartHome/hydrogen-home) | Server, dashboard, and integration SDKs for Rust and Python |
| [hydrogen-docs](https://github.com/Hydrogen-SmartHome/hydrogen-docs) | Setup guides, automation examples, and API references |
| [hydrogen-addons](https://github.com/Hydrogen-SmartHome/hydrogen-addons) | Official add-ons and instructions for contributing a package |
| [hydrogen-addon-template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template) | A working Python example with settings fields and tests |

## Contribute

Building an integration? [Start from the template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template/generate) and follow the [developer guide](https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/development.md). For bugs or feature requests, open an issue in the repository that owns the feature.

<div align="center">
  <br>
  <img src="https://raw.githubusercontent.com/Hydrogen-SmartHome/hydrogen-home/main/web/static/assets/hydrogen-180.png" width="56" alt="Hydrogen logo">
  <br>
  <sub><a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/automations.md">Automations</a> | <a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/protocol.md">MQTT protocol</a> | <a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/reference/websocket.md">WebSocket API</a> | <a href="https://github.com/Hydrogen-SmartHome/hydrogen-docs/blob/main/operations.md">Backup and troubleshooting</a></sub>
</div>
