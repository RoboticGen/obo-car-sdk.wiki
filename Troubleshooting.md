## Troubleshooting Page Markdown:

```markdown
# Troubleshooting

This page provides solutions to common issues when working with the OBOCar SDK.

## MicroPython on ESP32 Issues

If you encounter issues such as a **"Backend not ready"** warning or the program seems stuck:

1. **Press the Stop Button**:

   - In Thonny, click the red **Stop** button located at the top to interrupt any running code.

2. **Reset via Shell**:

   - If pressing the stop button doesn't resolve the issue:
     - Make sure you do not click or interact with the shell section in Thonny.
     - Instead, press **Ctrl + C** twice in quick succession to force a reset of the ESP32.

3. **Reconnect the Device**:

   - If the device still doesn't respond, unplug and replug your ESP32.
   - Go to `Run -> Configure Interpreter` and verify the **Target Port** is still correctly set.

4. **Reinstall MicroPython** (Optional):
   - If the problem persists, you may need to reinstall MicroPython using the instructions provided in the [Installation](Installation) guide.

## Motor Control Issues

- **Motors Not Moving**: 
  - Check wire connections to ensure they're properly connected.
  - Verify battery level and ensure the motors are receiving enough power.
  - Try testing each motor individually with simple forward/backward commands.

## OLED Display Issues

- **No Display**: 
  - Verify I2C connections (SDA and SCL).
  - Check if the display is properly powered.
  - Try scanning I2C bus to ensure the display is detected.

## Ultrasonic Sensor Issues

- **Invalid Readings**: 
  - Check connections for both trigger and echo pins.
  - Ensure sensors aren't too close to reflective surfaces.
  - Try testing each sensor individually with a simple distance measurement loop.

## Common Code Issues

- **ImportError**: 
  - Make sure obocar.py is correctly uploaded to the ESP32.
  - Check for typos in import statements.

- **Runtime Errors**: 
  - Check indentation and syntax.
  - Verify pin configurations match your hardware setup.
  - Ensure all required libraries are imported.

## Getting Help

If you continue to experience issues that aren't covered here, consider:
- Checking the repository issues page
- Creating a new issue with detailed information about your problem
- Reaching out to the community for support
