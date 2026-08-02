# Mini SIEM - Log Threat Detection System

A lightweight, standalone Security Information and Event Management (SIEM) application built with Python and Tkinter. This tool monitors, scans, and analyzes system log files in real-time or batch mode to detect security threats, block suspicious IP addresses, send email alerts for critical incidents, and generate comprehensive incident reports.

---

## 🌟 Key Features

- **🔐 User Authentication**: SHA-256 hashed authentication system to restrict access to authorized security administrators.
- **⚡ Real-Time Log Monitoring**: Continuously streams log files and detects threats as they occur.
- **📄 Batch Log Scanning**: Scans static log files to analyze past incidents.
- **🛡️ Threat Detection & Rule Engine**: Pre-loaded with 50+ threat detection rules covering:
  - SSH Brute Force Attempts
  - Root Login Escalations
  - Port Scanning Activity
  - SQL Injection Attempts
  - Cross-Site Scripting (XSS) Patterns
  - Malware & Ransomware Signatures
  - Unauthorized Access Denials
- **⚙️ Dynamic Rule Management**: Easily add or delete detection rules directly from the graphical user interface.
- **🎯 Automated IP Extraction & Blocking**: Automatically extracts IP addresses from matching log entries and tracks blocked IPs.
- **📧 Automated Email Notifications**: Sends SSL-encrypted email alerts via SMTP for **High** and **Critical** severity threat detections.
- **📊 Incident Reporting**: Exports detailed SIEM security reports (`.txt` format) with timestamped event details.
- **🖥️ Modern Dark Theme GUI**: Built-in dark mode dashboard with real-time statistical updates every 2 seconds.
- **📦 Standalone Executable**: Pre-packaged into a standalone Windows executable (`.exe`) with no Python installation requirement.

---

## 📁 Project Structure

```
LogThreatDetector/
├── dist/
│   └── main.exe              # Standalone executable file
├── build/                    # PyInstaller build artifacts
├── main.py                   # Main Python application source code
├── main.spec                 # PyInstaller specification file
├── rules.json                # Pre-configured threat detection rules list
├── alerts.db                 # SQLite database for storing alerts
├── incident_report.txt       # Sample exported security incident report
└── README.md                 # Project documentation
```

---

## 🔑 Default Credentials

To log into the system application:
- **Username**: `admin`
- **Password**: `admin123`

---

## 🚀 Getting Started

### Option 1: Running the Standalone Executable (Recommended)

1. Navigate to the `dist/` directory:
   ```cmd
   cd dist
   ```
2. Double-click or run `main.exe`:
   ```cmd
   main.exe
   ```
3. Log in with the default credentials (`admin` / `admin123`).

---

### Option 2: Running from Python Source Code

#### Prerequisites
- **Python 3.10+** (Tkinter is included by default with standard Windows Python installers).

#### Execution Steps
1. Clone or open the project folder in your terminal:
   ```cmd
   cd LogThreatDetector
   ```
2. Launch the application:
   ```cmd
   python main.py
   ```

---

## 🛠️ Building the Standalone Executable

If you modify `main.py` and want to compile a fresh standalone `.exe` binary, use **PyInstaller**:

1. Install PyInstaller:
   ```cmd
   python -m pip install pyinstaller
   ```
2. Build the single-file executable (GUI mode without console window):
   ```cmd
   python -m PyInstaller --onefile --noconsole main.py
   ```
3. The newly generated executable will be placed in `dist/main.exe`.

---

## 📖 How to Use

1. **Log In**: Launch the app and enter the credentials (`admin` / `admin123`).
2. **Select Log File**: In the **Dashboard** tab, click **Select Log File** and choose a `.log` or `.txt` file to inspect.
3. **Scan Logs**:
   - Click **Scan Existing Logs** to analyze static content.
   - Click **Start Real-Time Detection** to tail the log file for new entries in real time.
4. **View Alerts**: Check the **Alerts** tab to view detected threats, severity levels, target IP addresses, and matching log snippets.
5. **Manage Rules**: Navigate to the **Rules** tab to add new custom regex/string patterns or delete existing ones.
6. **Generate Report**: Click **Generate Report** on the Dashboard to save a timestamped SIEM report to your computer.

---

## 📜 License

This project is open-source and intended for educational, demonstration, and security monitoring purposes.
