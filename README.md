# Backpack Companion App

Android app, written in Java, that arms and disarms the security system of a smart backpack built with an ESP32. The app and the backpack communicate over MQTT.

When the system is armed, the backpack warns its owner by vibrating the shoulder strap if someone opens it without authorization.

> This repository contains the Android app only. The ESP32 firmware is not included. The app's interface is in Portuguese.

## How it works

```mermaid
flowchart LR
  App[Android app] -->|"1 = on, 0 = off"| Broker[MQTT broker]
  Broker -->|topic APP_PDE| ESP32[ESP32 in the backpack]
```

1. The opening screen leads to a page that explains the security system.
2. The control screen has a single button: green means **On**, red means **Off**.
3. Each tap publishes `1` or `0` to the `APP_PDE` topic.
4. The app also subscribes to that topic and shows each message it receives on screen.

## Tech stack

- Java 8 and the Android SDK (minimum API 21, target API 33)
- [Eclipse Paho](https://eclipse.dev/paho/) MQTT client
- Material Components and ConstraintLayout
- Gradle 8.0 with the Kotlin DSL

## Project structure

| File | Purpose |
| --- | --- |
| [`MainActivity.java`](app/src/main/java/com/example/app_pde/MainActivity.java) | Opening screen, with a fade animation |
| [`TerceiraActivity.java`](app/src/main/java/com/example/app_pde/TerceiraActivity.java) | Instructions screen |
| [`SegundaActivity.java`](app/src/main/java/com/example/app_pde/SegundaActivity.java) | Control screen: toggles the alarm and listens for messages |
| [`MqttManager.java`](app/src/main/java/com/example/app_pde/MqttManager.java) | Connects, publishes and subscribes to the MQTT broker |

## Running the app

You need Android Studio, an Android device or emulator, and an MQTT broker, such as [Mosquitto](https://mosquitto.org/), that the device can reach.

1. Clone the repository and open it in Android Studio:

   ```bash
   git clone https://github.com/andre-franciosi/Backpack-Companion-App.git
   ```

2. In `SegundaActivity.java`, set your broker's address, client ID, username, password and port in the `MqttManager` constructor.
3. Run the app on the device.

To test without the backpack, subscribe to the topic from a terminal and tap the button in the app:

```bash
mosquitto_sub -h <broker-address> -u <username> -P <password> -t APP_PDE
```

## Known limitations

- The broker settings are hardcoded and the connection is not encrypted, so use the app only on a local test network.
- The app connects on the main thread and does not reconnect if the connection drops.
- The button shows the last state chosen in the app, not a state confirmed by the backpack.
