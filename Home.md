# Home
## Welcome to the Pits n' Giggles wiki!

*Pits n' Giggles* is an F1 sim racing telemetry dashboard designed for sim racing enthusiasts. It provides real-time telemetry data, allowing drivers to analyze performance, compare stats, and optimize their driving strategy. It also supports saving session data so that it can be reviewed later.

---

# Installation
This is covered in the readme of the github page.

---

# Configuration
*Pits n' Giggles* uses an INI file for configuration. This config file is produced when the app is run for the first time.
The app is designed to run out of the box, while allowing advanced control by editing the png_config.ini file

## UI/Frontend configuration
The UI has a few customizable parameters that can be accessed via the settings menu by clicking the gear button on the top right.

## Server/Backend configuration
The *Pits n' Giggles* server can be configured by editing the above specified ini file.

### INI File Sections and Keys

#### `[Network]`
- **telemetry_port**: The port on which telemetry data is received.
- **server_port**: The port on which the app serves data.
- **udp_custom_action_code**: Custom UDP action code for user-defined inputs.
- **udp_tyre_delta_action_code**: UDP action code for tracking tyre delta values.

#### `[Capture]`
- **packet_capture_mode**: Defines packet capture mode (`disabled`, `enabled`).
- **post_race_data_autosave**: Automatically saves data after the race if set to `True`.

### `[Display]`
- **refresh_interval**: Time interval (ms) for refreshing data.
- **disable_browser_autoload**: If `True`, prevents automatic browser loading of the dashboard.

#### `[Logging]`
- **log_file**: Name of the log file where telemetry logs are stored.
- **log_file_size**: Maximum size (in bytes) of the log file before rotation.

#### `[Privacy]`
- **process_car_setup**: If `False`, car setup data will not be processed.

#### `[Forwarding]`
- **target***: Targets to forward the UDP telemetry packets to. The target rule should be of the form <ip-addr>:<port><br/>
Any number of targets can be defined, as long as they are prefixed by the keyword *target*

#### `[Stream Overlay]`
- **show_sample_data_at_start**: If `False`, disables sample data at startup. Enabling this is useful for setting up the overlays on OBS, as they dont appear blank/empty.

---

# Features
## Real-time telemetry updates
### Time Trial Mode

### Other Events Mode

## Advanced Data Visualization

## Save data viewer
## OBS overlay integration

---

# Usage
After launching the app:
1. Open the web UI at `http://localhost:5000`.
2. Configure telemetry display settings.
3. Analyze real-time stats and make adjustments.

---

# Instructions
### Setting up the telemetry dashboard:
1. Start the app.
2. Connect your sim racing game to send telemetry data.
3. Customize the dashboard layout as needed.

---

# OBS Integration
To integrate with OBS:
1. Add a **Browser Source** in OBS.
2. Set the URL to `http://localhost:5000/overlay`.
3. Adjust the size and position as needed.

---

# Troubleshooting
### App won't start?
- Ensure Python is installed.
- Check that all dependencies are installed.

### No telemetry data?
- Verify your sim racing game is sending data.
- Check the network connection.

---

# FAQ
**Q: Does this work with all F1 games?**  
A: It supports games that output telemetry in a compatible format.

**Q: Can I customize the overlay?**  
A: Yes, the UI and charts are configurable through `config.ini`.

**Q: Can I run this on a different device?**  
A: Yes, you can access it over LAN using your local IP.

---
