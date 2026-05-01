# SigPlay

[中文](./README.md) | English

SigPlay is a Qt6 desktop tool for arbitrary signal plotting over MQTT. It is designed for live waveform inspection, layout switching, and troubleshooting during integration work. The application turns raw MQTT topic values into readable signal curves for bench testing, device monitoring, and trend analysis.

![SigPlay UI preview](./demo.png)

## Features

- MQTT-based ingestion for arbitrary signal data
- Automatic signal metadata discovery with name, unit, color, and line-style support
- Two display modes: `Split` and `Overlay`
- A left-side signal panel with show/hide control
- Inspectable plots after pausing the live stream
- Suitable as a desktop signal viewer and easy to pair with other MQTT publishers

## Use Cases

- Inspect key time-series signals during device runtime
- Visualize MQTT data produced by test rigs, simulators, or scripts
- Compare multiple signals during integration and bring-up
- Pause the live stream to inspect local waveform details, cursor time, and values

## UI Overview

SigPlay currently provides two core viewing areas:

- `Signal Panel`: shows visible signals, color, current value, and unit
- `Plot Area`: renders live curves in `Split` or `Overlay` layout

The main menu exposes:

- `Live -> Connect MQTT...`: configure and connect to a broker
- `Live -> Pause` / `Resume`: pause or resume the live stream
- `View -> Split Mode` / `Overlay Mode`: switch curve layout
- `Help -> Export Diagnostics...`: export diagnostic data

## Getting Started

### 1. Launch the Application

- Run the packaged `SigPlay` binary directly
- Open the main window and use the menus to connect to MQTT and inspect curves

### 2. Connect to an MQTT Broker

1. Start a local or network-accessible MQTT broker
2. Launch SigPlay
3. Open `Live -> Connect MQTT...`
4. Enter the broker `Host` and `Port`
5. Click `OK` to connect

Default broker settings:

- `127.0.0.1`
- `1883`

### 3. Observe and Interact

- After connection, SigPlay subscribes to the metadata and data topics
- New signals are added to the signal panel automatically
- While running, plots refresh continuously and the signal panel is read-only
- Click `Live -> Pause` to inspect the current time window and switch visibility
- Click `Resume` to return to live updates

### 4. Switch Display Modes

- `Split Mode`: each visible signal gets its own subplot
- `Overlay Mode`: multiple visible signals are drawn in one shared plot

Display mode only changes presentation. It does not alter the underlying signal history.

## MQTT Topic Interface

In the current version, SigPlay is an MQTT subscriber that consumes signal metadata and signal points.
It does not define control topics, command topics, or request/ack exchanges.

### Topic List

- `sigplay/meta/#`: signal metadata topic prefix
- `sigplay/data`: signal data topic

### Subscription Rules

After connecting to MQTT, SigPlay automatically subscribes to:

- `sigplay/meta/#`
- `sigplay/data`

### Signal Metadata

Metadata is published under `sigplay/meta/<signal_name>` as a JSON object.

Example:

```json
{
  "source": "demo",
  "name": "motor_speed",
  "displayName": "Motor Speed",
  "unit": "rpm",
  "min": 800,
  "max": 2200,
  "lineMode": "smooth",
  "color": "#d14b3d"
}
```

Field descriptions:

- `source`: signal source, usually `mqtt`
- `name`: internal signal name
- `displayName`: display name
- `display_name`: compatibility alias for `displayName`
- `unit`: unit string
- `min`: suggested minimum value
- `max`: suggested maximum value
- `lineMode`: curve style
- `line_mode`: compatibility alias for `lineMode`
- `render.lineMode`: compatibility alias inside nested render config
- `render.line_mode`: compatibility alias inside nested render config
- `color`: curve color, using a Qt-readable color string

Supported `lineMode` values:

- `linear`
- `step`
- `smooth`
- `points`

Missing fields are filled with defaults when possible.

### Signal Data

`sigplay/data` supports two payload shapes. SigPlay prefers `points`, and falls back to `b` + `p`.

#### Format A: `points`

Example:

```json
{
  "source": "mqtt",
  "points": [
    [1713752130123, "motor_speed", 1520.5],
    [1713752130323, "bus_voltage", 24.1]
  ]
}
```

Field descriptions:

- `source`: signal source, defaults to `mqtt`
- `points`: array of point records
- Each point has the shape `[time_ms, signal_name, value]`
- `time_ms`: timestamp in milliseconds
- `signal_name`: signal name
- `value`: numeric sample value

#### Format B: `b` + `p`

Example:

```json
{
  "source": "mqtt",
  "b": 1713752130123000,
  "p": [
    [0, "motor_speed", 1520.5],
    [2000, "bus_voltage", 24.1]
  ]
}
```

Field descriptions:

- `b`: batch base timestamp in microseconds
- `p`: array of point records
- Each point has the shape `[delta_us, signal_name, value]`
- `delta_us`: offset from `b` in microseconds
- `signal_name`: signal name
- `value`: numeric sample value

### Behavior

- Unknown signals are created with default metadata automatically
- The default metadata uses the signal name as the display name and assigns a default color
- Newly discovered signals are added to the signal panel during live ingestion
- Timestamps are converted to seconds before entering the plotting layer

## Product Positioning

SigPlay focuses on arbitrary signal plotting over MQTT, with these priorities:

- A desktop signal viewer for end users
- Clear support for live waveform inspection, layout switching, and diagnostics export
- A lightweight MQTT wire format that is easy to consume from host applications, scripts, and test systems
