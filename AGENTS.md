# how-to-control-smart-lights-with-harmonyos-and-mqtt

HarmonyOS smart watch codelab that controls a smart light over MQTT. The single screen has two buttons ("OPEN LAMP ON", "OPEN LAMP OFF") that publish a command to the topic `home/livingroom/control` through the `@ohos/mqtt` client; the same client subscribes to a topic and logs incoming `1`/`0` payloads as lamp on/off commands. The other side is any MQTT client on the same broker (the README uses HiveMQ Cloud and the Android app MQTT Dash, or an ESP32/ESP8266). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.1(21), compatible 5.0.5(17) (`build-profile.json5`) |
| Kits | None beyond the template (Ability Kit, ArkUI, Performance Analysis Kit) |
| Third-party packages | `@ohos/mqtt` `^2.0.25` (root `oh-package.json5`), MQTT v5 client |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Two buttons calling `turnOnDashboard()` / `turnOffDashboard()` |
| `entry/src/main/ets/pages/MqttManager.ets` | Creates the `MqttClient`, connects, subscribes, `messageArrived` handler, `sendLightCommand()` |
| `oh-package.json5` | Declares `@ohos/mqtt` |

## Before it runs

All connection values are hard-coded in `MqttManager.ets`:

| Value | Where | Fill with |
|---|---|---|
| Broker URL | `url: 'tcp://XXX.XXX.XXX:XXXX'` in the constructor | Your broker, e.g. `tcp://<host>:1883` |
| Credentials | `userName`, `password` in `connect()` (empty) | Broker user and password; do not commit real ones |
| Subscribe topic | `topic: ''` in `connect()` | The topic the dashboard publishes to |
| Client id | `clientId: 'Harmony_User'` | A unique id if several watches connect |

The watch needs internet access, and a second MQTT client (MQTT Dash, ESP board) on the same broker to see the commands.

## How publishing works

- `MqttManager` connects in its constructor, so the connection starts when `Index` is created.
- `sendLightCommand()` checks `isConnected()`. Connected: publishes with QoS 1 and no `retained` flag. Not connected: calls `reconnect()` and publishes `ON`/`OFF` with `retained: true` right away, without waiting for the reconnect.
- The two branches send different payloads (see the README of the dashboard side before changing them), and incoming messages are only logged; nothing on screen reflects the lamp state.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later (target API 21); the first sync runs `ohpm install` for `@ohos/mqtt`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch and watch the topic on the dashboard client. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Never commit broker credentials; keep the placeholders in `MqttManager.ets`.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
