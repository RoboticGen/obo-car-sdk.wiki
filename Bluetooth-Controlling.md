<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the complete Markdown code for your OBOCar Bluetooth Controller wiki page:</p>
<pre><code class="language-markdown"># OBOCar Bluetooth Controller

## Overview
The OBOCar Bluetooth Controller is a MicroPython implementation that enables remote control of the OBOCar robot via Bluetooth Low Energy (BLE). This project allows users to control their OBOCar using a smartphone with the Dabble app, providing gamepad-like functionality for movement control and additional features like a horn.

## Features
- **Wireless Control**: Control your OBOCar remotely via Bluetooth Low Energy
- **Gamepad Interface**: Use the Dabble app's gamepad module for intuitive control
- **Directional Control**: Move forward, backward, left, and right using the D-pad
- **Additional Actions**: Activate horn and other features using the button pad
- **Real-time Communication**: Bidirectional communication between app and OBOCar
- **Easy Setup**: Simple installation and configuration process

## Requirements
- OBOCar with ESP32 microcontroller
- MicroPython firmware installed on ESP32
- Smartphone with Bluetooth capability
- [Dabble App](https://play.google.com/store/apps/details?id=io.dabbleapp) installed on smartphone

## Installation

### Setting Up the OBOCar
1. Clone or download the repository to your local machine
2. Connect your ESP32-based OBOCar to your computer
3. Use a MicroPython IDE like [Thonny](https://thonny.org/) to upload the `ble_controller.py` file to your ESP32
4. Create a `boot.py` file that imports and runs the BLE controller (see example below)
5. Upload the `boot.py` file to your ESP32

### Example boot.py
```python
# boot.py
import ble_controller

# Start the BLE controller for the OBOCar
try:
    print("Starting OBOCar BLE Controller...")
    ble_controller.ble_car_demo()
except Exception as e:
    print("Error starting BLE controller:", e)
</code></pre>
<h2>Usage</h2>
<h3>Connecting to OBOCar</h3>
<ol>
<li>Power on your OBOCar</li>
<li>Open the Dabble app on your smartphone</li>
<li>Enable Bluetooth on your smartphone</li>
<li>In the Dabble app, scan for and connect to the "OBO" device</li>
<li>Select the "Gamepad" module in the Dabble app</li>
</ol>
<h3>Control Functions</h3>
<p>The OBOCar can be controlled using the following buttons in the Dabble Gamepad:</p>

Button | Function
-- | --
Up Arrow (D-pad) | Move forward
Down Arrow (D-pad) | Move backward
Left Arrow (D-pad) | Turn left
Right Arrow (D-pad) | Turn right
Square Button | Activate horn
Other Buttons | Can be customized for additional functions


<p><img src="https://github.com/user-attachments/assets/3b21763c-9e5a-4d66-b248-1d211155ac3d" alt="Gamepad Layout"></p>
<h2>Technical Details</h2>
<h3>BLE Service Implementation</h3>
<p>The OBOCar Bluetooth Controller implements a Nordic UART Service (NUS) that allows bidirectional communication between the smartphone and the OBOCar. The service is identified by the UUID <code>6E400001-B5A3-F393-E0A9-E50E24DCCA9E</code>.</p>
<h3>Protocol</h3>
<p>The Dabble app sends an 8-byte packet to the OBOCar with the following format:</p>
<ul>
<li>Byte 0: Header (0xFF)</li>
<li>Bytes 1-4: Various control data</li>
<li>Byte 5: Additional command data</li>
<li>Byte 6: Directional command data</li>
<li>Byte 7: Reserved/checksum</li>
</ul>
<h3>Command Interpretation</h3>
<ul>
<li>When Byte 6 = 0x01: Move forward</li>
<li>When Byte 6 = 0x02: Move backward</li>
<li>When Byte 6 = 0x04: Turn left</li>
<li>When Byte 6 = 0x08: Turn right</li>
<li>When Byte 5 = 32: Activate horn</li>
<li>Other values: Stop all movement</li>
</ul>
<h2>Customization</h2>
<p>You can customize the behavior of the OBOCar Bluetooth Controller by modifying the <code>on_rx()</code> function in the <code>ble_controller.py</code> file. This allows you to:</p>
<ul>
<li>Change the movement speed</li>
<li>Add new button mappings</li>
<li>Implement additional features</li>
<li>Modify the response messages sent to the app</li>
</ul>
<h2>Troubleshooting</h2>
<h3>Common Issues</h3>
<ol>
<li>
<p><strong>OBOCar not responding to commands</strong></p>
<ul>
<li>Ensure the OBOCar is powered on</li>
<li>Check if the Bluetooth connection is established</li>
<li>Verify that the correct module is selected in the Dabble app</li>
</ul>
</li>
<li>
<p><strong>Cannot connect to OBOCar</strong></p>
<ul>
<li>Restart the OBOCar</li>
<li>Ensure Bluetooth is enabled on your smartphone</li>
<li>Check if the OBOCar is within Bluetooth range</li>
</ul>
</li>
<li>
<p><strong>Erratic movement</strong></p>
<ul>
<li>Check battery levels of the OBOCar</li>
<li>Verify motor connections</li>
<li>Adjust speed settings in the code if necessary</li>
</ul>
</li>
</ol>
<h2>Code Repository</h2>
<p>The complete code for the OBOCar Bluetooth Controller can be found in the <a href="https://github.com/obo-car/OBOCar-Bluetooth-Controller">GitHub repository</a>.</p>
<h2>Contributing</h2>
<p>Contributions to the OBOCar Bluetooth Controller project are welcome! Here's how you can contribute:</p>
<ol>
<li>Fork the repository</li>
<li>Create a new branch for your feature</li>
<li>Implement your changes</li>
<li>Submit a pull request</li>
</ol>
<h2>License</h2>
<p>This project is licensed under the MIT License - see the LICENSE file for details.</p>
<pre><code></code></pre>
</body></html><!--EndFragment-->
</body>
</html>Here's the complete Markdown code for your OBOCar Bluetooth Controller wiki page:

```markdown
# OBOCar Bluetooth Controller

## Overview
The OBOCar Bluetooth Controller is a MicroPython implementation that enables remote control of the OBOCar robot via Bluetooth Low Energy (BLE). This project allows users to control their OBOCar using a smartphone with the Dabble app, providing gamepad-like functionality for movement control and additional features like a horn.

## Features
- **Wireless Control**: Control your OBOCar remotely via Bluetooth Low Energy
- **Gamepad Interface**: Use the Dabble app's gamepad module for intuitive control
- **Directional Control**: Move forward, backward, left, and right using the D-pad
- **Additional Actions**: Activate horn and other features using the button pad
- **Real-time Communication**: Bidirectional communication between app and OBOCar
- **Easy Setup**: Simple installation and configuration process

## Requirements
- OBOCar with ESP32 microcontroller
- MicroPython firmware installed on ESP32
- Smartphone with Bluetooth capability
- [Dabble App](https://play.google.com/store/apps/details?id=io.dabbleapp) installed on smartphone

## Installation

### Setting Up the OBOCar
1. Clone or download the repository to your local machine
2. Connect your ESP32-based OBOCar to your computer
3. Use a MicroPython IDE like [Thonny](https://thonny.org/) to upload the `ble_controller.py` file to your ESP32
4. Create a `boot.py` file that imports and runs the BLE controller (see example below)
5. Upload the `boot.py` file to your ESP32

### Example boot.py
```python
# boot.py
import ble_controller

# Start the BLE controller for the OBOCar
try:
    print("Starting OBOCar BLE Controller...")
    ble_controller.ble_car_demo()
except Exception as e:
    print("Error starting BLE controller:", e)
```

## Usage

### Connecting to OBOCar
1. Power on your OBOCar
2. Open the Dabble app on your smartphone
3. Enable Bluetooth on your smartphone
4. In the Dabble app, scan for and connect to the "OBO" device
5. Select the "Gamepad" module in the Dabble app

### Control Functions
The OBOCar can be controlled using the following buttons in the Dabble Gamepad:

| Button | Function |
|--------|----------|
| Up Arrow (D-pad) | Move forward |
| Down Arrow (D-pad) | Move backward |
| Left Arrow (D-pad) | Turn left |
| Right Arrow (D-pad) | Turn right |
| Square Button | Activate horn |
| Other Buttons | Can be customized for additional functions |

![Gamepad Layout](https://github.com/user-attachments/assets/3b21763c-9e5a-4d66-b248-1d211155ac3d)

## Technical Details

### BLE Service Implementation
The OBOCar Bluetooth Controller implements a Nordic UART Service (NUS) that allows bidirectional communication between the smartphone and the OBOCar. The service is identified by the UUID `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`.

### Protocol
The Dabble app sends an 8-byte packet to the OBOCar with the following format:
- Byte 0: Header (0xFF)
- Bytes 1-4: Various control data
- Byte 5: Additional command data
- Byte 6: Directional command data
- Byte 7: Reserved/checksum

### Command Interpretation
- When Byte 6 = 0x01: Move forward
- When Byte 6 = 0x02: Move backward
- When Byte 6 = 0x04: Turn left
- When Byte 6 = 0x08: Turn right
- When Byte 5 = 32: Activate horn
- Other values: Stop all movement

## Customization
You can customize the behavior of the OBOCar Bluetooth Controller by modifying the `on_rx()` function in the `ble_controller.py` file. This allows you to:

- Change the movement speed
- Add new button mappings
- Implement additional features
- Modify the response messages sent to the app

## Troubleshooting

### Common Issues
1. **OBOCar not responding to commands**
   - Ensure the OBOCar is powered on
   - Check if the Bluetooth connection is established
   - Verify that the correct module is selected in the Dabble app

2. **Cannot connect to OBOCar**
   - Restart the OBOCar
   - Ensure Bluetooth is enabled on your smartphone
   - Check if the OBOCar is within Bluetooth range

3. **Erratic movement**
   - Check battery levels of the OBOCar
   - Verify motor connections
   - Adjust speed settings in the code if necessary

## Code Repository
The complete code for the OBOCar Bluetooth Controller can be found in the [[GitHub repository](https://github.com/obo-car/OBOCar-Bluetooth-Controller)](https://github.com/obo-car/OBOCar-Bluetooth-Controller).

## Contributing
Contributions to the OBOCar Bluetooth Controller project are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch for your feature
3. Implement your changes
4. Submit a pull request

## License
This project is licensed under the MIT License - see the LICENSE file for details.
```