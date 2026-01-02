I was really surprised by how easy to use the ESP-IDF rainmaker framework made the basics of IoT development.  
I was able to:
* Compile a simple switch example in VS Code on a VMWare Linux VM.  
* Push software through the serial port (shared through VM), and do log monitoring with the ESP-IDF Monitor.
* Connect the device to my wifi through the ESP Rainmaker app on my Pixel.
* Turn the switch on and off with the ESP Rainmaker app (which sent messages through the cloud).
* Rebuild the software with a simple log addition, upload the binary, and push it to the device via an OTA Firmware update.  
<img width="1486" height="454" alt="Screenshot 2026-01-02 121512" src="https://github.com/user-attachments/assets/5574c384-e33b-47ca-bade-2e18fef790ea" />


Overall impression: Built in wifi/BLE provisioning, MQTT back end, a starter mobile app framework and backend for device management, OTA out of the box makes this platform very compelling.