🔧 SoBLixer Tool
Advanced Mobile Device Forensic & Diagnostic Utility
________________________________________
📋 Overview
SoBLixer Tool is a professional Windows desktop application designed for mobile device forensic analysis, diagnostic reporting, and security research on Samsung Android devices.
The tool provides a comprehensive suite of features for device information extraction, USB debugging management, and forensic data acquisition — all through an intuitive, modern dark-themed interface.
________________________________________
✨ Features
Feature	Description
📱 Device Information Reader	Extract detailed hardware & software info via modem COM port
🔓 FRP Bypass Suite	Multiple advanced methods for Factory Reset Protection removal
🐞 ADB Debug Enabler	Enable USB debugging via AT commands for locked devices
🔍 Digital Forensic Analysis	Full logical acquisition with SHA-256 verification
📊 Forensic Report Generator	Auto-generated reports with chain of custody documentation
🔌 USB Port Detection	Auto-detect Samsung modem ports with VID/PID scanning
🛡️ Hash Verification	SHA-256 integrity checks for all extracted artifacts
_<img width="1385" height="889" alt="Screenshot 2026-07-23 004224" src="https://github.com/user-attachments/assets/daa70f67-915a-46bd-b2ad-74ad753d4cf6" />
_______________________________________
🖥️ Screenshots
(Screenshots will be added here)
________________________________________
📥 Download
Latest Release
Version	Date	Download
v2.0.0	2026-07-22	SoBLixer-Tool-v2.0.0.zip

System Requirements
•	OS: Windows 7 / 8 / 10 / 11 (64-bit recommended)
•	.NET Framework: 4.7.2 or higher
•	USB Drivers: Samsung USB Modem Drivers
•	Privileges: Administrator (for COM port access)
________________________________________
🚀 Quick Start
1. Installation
1. Download the latest release ZIP
2. Extract to your preferred directory
3. Run SoBLixerTool.exe as Administrator
2. Device Connection
1. Connect your Samsung device via USB
2. Install Samsung USB drivers if prompted
3. The tool will auto-detect the modem COM port
3. Basic Usage
1. Click "Read Info" to extract device information
2. Use "Enable ADB" to activate USB debugging
3. Run "Digital Analysis" for forensic acquisition
4. Reports are saved to Documents\SamsungForensicReports\
________________________________________
📁 Report Output
All forensic reports are organized in timestamped directories:
Documents\SamsungForensicReports\
└── Report_20260722_235200\
    ├── device_info.txt
    ├── installed_apps.txt
    ├── sms_messages.txt
    ├── call_logs.txt
    ├── contacts.txt
    ├── system_properties.txt
    ├── Media\
    ├── Downloads\
    ├── wifi_networks.txt
    ├── system_logs.txt
    ├── accounts.txt
    ├── diagnostics.txt
    ├── hash_manifest.txt
    └── FORENSIC_REPORT.txt

________________________________________
 <img width="1384" height="902" alt="Screenshot 2026-07-23 004232" src="https://github.com/user-attachments/assets/2d4fe960-0cd5-44db-984f-f390af0dc81a" />
⚠️ Disclaimer
This tool is intended for legitimate forensic analysis, security research, and device recovery purposes only.
•	The author is not responsible for any misuse of this software
•	Always ensure you have proper authorization before analyzing any device
•	FRP bypass features should only be used on devices you own or have explicit permission to modify
•	Some features may void device warranty




________________________________________



🛠️ Build from Source
Prerequisites
•	Visual Studio 2019/2022
•	.NET Framework 4.7.2 SDK
•	Windows SDK
Build Steps
git clone https://github.com/yourusername/SoBLixer-Tool.git
cd SoBLixer-Tool
msbuild SoBLixerTool.csproj /p:Configuration=Release


________________________________________
📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

________________________________________
🙏 Acknowledgments
•	Samsung USB Driver Team
•	Android Open Source Project
•	Mobile forensic research community


________________________________________
Made with ❤️ for the mobile security community
⭐ Star this repo • 🐛 Report Bug • 💡 Request Feature
