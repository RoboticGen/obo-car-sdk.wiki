# Installation

This guide will walk you through setting up your development environment for using the OBOCar SDK.

## Prerequisites

1. **Install Thonny IDE**:

   - Download and install Thonny IDE from [Thonny.org](https://thonny.org/)

2. **Install MicroPython on ESP32**:

   - Open Thonny IDE
   - Go to `Run -> Configure Interpreter`
   - In the "Interpreter" section, select:
     - **MicroPython (ESP32)** under "MicroPython family"
     - For the "Port," choose **< Try to detect port Automatically >**
   - Click **Install or update MicroPython (esptool)**
   - Choose:
     - For the "Target Port," choose the correct **Target Port** for your ESP32 (e.g., `COM3`, `COM4`, `/dev/ttyUSB0`)
     - **MicroPython family**: ESP32
     - **Variant**: Espressif ESP32 / WROOM
   - Click **Install** to flash MicroPython onto your ESP32

## Installing the OBOCar SDK

3. **Upload the OBOCar SDK**:

   - Create a new file in Thonny
   - Copy the contents of `obocar.py` into the file
   - Click Save
   - Select 'Micropython device'
   - Rename as `obocar.py`
   - Select OK

4. **Upload the Test Code**:
   - Create a new file in Thonny
   - Copy the contents of `boot.py` into the file
   - Click Save
   - Select 'Micropython device'
   - Rename as `boot.py`
   - Select OK
   - Note: If a dialogue box appears asking about overwriting, click OK

Once MicroPython is installed, you can connect to the ESP32 via Thonny and start using the SDK. Continue with the [Usage](Usage) guide to learn how to use the OBOCar SDK features!