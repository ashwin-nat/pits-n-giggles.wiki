# Home
## Welcome to the Pits n' Giggles wiki!

*Pits n' Giggles* is an F1 sim racing telemetry dashboard designed for sim racing enthusiasts. It provides real-time telemetry data, allowing drivers to analyze performance, compare stats, and optimize their driving strategy. It also supports saving session data so that it can be reviewed later.

---

# Installation
This is covered in the readme of the github page.

# Setup in game
Enable UDP telemetry in port 20777 (default port).  
Broadcast is not recommended, but is an easy way to setup if you're running this app on another device  
![image](https://github.com/user-attachments/assets/e57961af-71ce-4ecf-8e2c-760eb6bad925)

The UDP format field can be left in the default value
The "Your Telemetry" field needs to be set to "Public" and "Show Player Names" to "Yes"

[Video Tutorial](https://www.youtube.com/watch?v=L4qX2E-wRFQ)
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
**NOTE: The right side pane is only supported on F1 24 onwards. This is a new feature of F1 24
![image](https://github.com/user-attachments/assets/fc4cd9d4-d20c-4684-af96-fc475e013836)

### Race/FP/Quali - Main dashboard
![image](https://github.com/user-attachments/assets/fbae3ca6-518b-49ce-8166-187fd23524a2)

## Advanced Data Visualization

### Per driver charts
These can be accessed by clicking on a driver's name
![image](https://github.com/user-attachments/assets/cf2dfc07-26a8-4f90-a808-0874ffc0b821)
![image](https://github.com/user-attachments/assets/fb9d27d3-83a9-4568-bacc-0a70362f9bb0)
![image](https://github.com/user-attachments/assets/48d209a2-639b-430b-a41b-eed1449e1eed)

### Overall Race Stats
![image](https://github.com/user-attachments/assets/1e3033d4-160e-4e8d-ae65-609b8853bec5)

## Save data viewer
![image](https://github.com/user-attachments/assets/624629ff-c09b-4526-92c9-c131067c9202)  
Opening the png_save_data_viewer app opens a very small UI window  
When a race's JSON file is opened, the dashboard should automatically open in your browser.

## OBS overlay integration
![image](https://github.com/user-attachments/assets/20153730-27b4-4a73-8b93-14de5e8f59a0)  
The following OBS overlay elements are available
1. Lap time history (of previous 5 laps)
1. Track/air temp, track limit warnings count, pit lane speed limit and speed trap record (F1 24 onwards)
1. Weather forecast (5 samples)
1. G-force circle
1. Input telemetry - throttle, brake and steering
1. Last lap pace comparison - between player, driver in front and driver behind

To add this on your stream, add the following end-point as a browser source *http://localhost:5000/player-stream-overlay*  
It is recommended to set the display size to 1920x1080

I'd recommend adding multiple sources (one per overlay element) and naming them. Add these all into a nested source to allow easy on/off  
Below is a screenshot of my OBS settings  
![image](https://github.com/user-attachments/assets/60bd8fbc-3d9f-4afa-94ca-4c5a544831d5)

---

# FAQ
**Q: Does this work with all F1 games?**  
A: It supports F1 titles from F1 23 onward. Some features may only be supported on certain titles, since they rely on telemetry data points that have been only added later on. E.g. speed trap record per driver (this was added in F1 24)

**Q: There's a bug, how do I report it?**  
A: Please report bugs in the issues section of this github page. Please include the following
1. Version number
1. Detailed description explaining what is wrong, and if required, what is the right/expected behaviour
1. Trigger: How to reproduce this bug
1. Log file: The png.log file is generated in the same folder as the app. This is very helpful.
1. (Optional): Post race save JSON file.


**Q: I'm on console, how can I use Pits n' Giggles?**  
A: It should work, though I've not tested it. Enter the IP address of the device on which Pits n' Giggles is running as the "UDP IP Address" or enable "UDP Broadcast" in the F1 game settings menu on the console and all the data should go to the telemetry tool.

**Q: Can I run this on a different device?**  
A: Yes, you can access it over LAN using your local IP. In theory, it should also work over VPN like Hamachi/Radmin, as long as unicast mode is used

**Q: How do I make Pits n' Giggles work when playing with my steering wheel?**  
A: Many modern operating systems allow only one app to be listening on a specific UDP port. In this case, there are 2 apps that want to receive telemetry data  
Below is what your PC would be trying to do. In this case, only the app that was launched first will receive  
![bad-cfg](https://github.com/user-attachments/assets/747e3694-3d21-4325-8d10-b3a3122857f1)

To circumvent this, please use the forwarding feature of Pits n' Giggles, which can be setup by editing the config ini file (refer to the configuration section in this wiki).
Now, Pits n' Giggles will only receive the data directly from the F1 game, and will forward the data to any other interested apps
![good-cfg](https://github.com/user-attachments/assets/178a5138-f8f7-4fb7-b9af-0c2a433043fd)

**Q: Is this cheating in a racing league?**  
A: Well if the league requires you to expose your car's data, I see no reason why you can't read that data and make smart decisions.
All this tool does is read the game's telemetry data, present it in an organized way and perform some maths on it. Not everybody has the luxury
of having a dedicated race engineer, and those without one should not be at a disadvantage.

**Q: How can I support this app?**  
A: I'm not really doing this for financial gain and I believe sim racing telemetry software, atleast at a basic level should be accessible to everyone.  
If you really want to support, please feel free to open pull requests. If you're not a programmer, the documentation can always be updated  


---
