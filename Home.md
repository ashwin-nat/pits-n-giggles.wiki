# Home
## Welcome to pits_n_giggles

*pits_n_giggles* is an F1 telemetry dashboard designed for sim racing enthusiasts. It provides real-time telemetry data, allowing drivers to analyze performance, compare stats, and optimize their driving strategy.

---

# Installation
## Windows
1. Download the latest release from [GitHub Releases](https://github.com/your-repo/releases).
2. Extract the ZIP file.
3. Run `run.bat` to start the app.

## Linux
1. Clone the repository:
   ```sh
   git clone https://github.com/your-repo.git
   cd pits_n_giggles
   ```
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
3. Run the app:
   ```sh
   python app.py
   ```

---

# Configuration
*pits_n_giggles* uses an INI file for configuration. Edit the settings in `config.ini` to customize preferences.

Example `config.ini`:
```ini
[General]
is24HourFormat = true
relativeDelta = false
```

---

# Features
- Real-time telemetry updates
- Customizable chart displays
- OBS overlay integration
- Configurable UI settings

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
