```
  _____ ___ ____  _______        _    _     _       
 |  ___|_ _|  _ \| ____\ \      / \  | |   | |      
 | |_   | || |_) |  _|  \ \    / _ \ | |   | |      
 |  _|  | ||  _ <| |___  \ \  / ___ \| |___| |___   
 |_|   |___|_| \_\_____|  \_\/_/   \_\_____|_____|  
                                                    
  ____  _____ _____ _____ ____ _____ ___  ____  
 |  _ \| ____|_   _| ____/ ___|_   _/ _ \|  _ \ 
 | | | |  _|   | | |  _|| |     | || | | | |_) |
 | |_| | |___  | | | |__| |___  | || |_| |  _ < 
 |____/|_____| |_| |_____\____| |_| \___/|_| \_\
```
FIREWALL-DETECTOR
An efficient Python automation wrapper for 'Wafw00f'. This tool is designed 
to help penetration testers and security researchers identify the presence of 
Web Application Firewalls (WAF) protecting a target website, providing 
essential intelligence before starting a security audit.

**Features**
* **Comprehensive Detection:** Identifies over 100 different WAF solutions (Cloudflare, Akamai, AWS WAF, etc.).
* **Interactive Loop:** Allows multiple site scans in a single session without restarting the script.
* **Automated Visuals:** Features a professional ASCII header using 'figlet'.
* **Simple Interface:** Streamlines complex command-line arguments into a single user input.

**Prerequisites**
The following tools are required for the script to function correctly:
* Python 3.x
* Wafw00f: The core detection engine (Must be installed).
* Figlet: (The script attempts to install this automatically via apt).

**Installation**

Clone the repository:
   * git clone https://github.com/Tde99/Firewall-Detector.git

Navigate to the directory:
   * cd Firewall-Detector

Make the script executable:
   * chmod +x firewall_detector.py

**Usage**
To ensure the script can install dependencies and run network scans, execute with sudo:

sudo python3
