# Frequently Asked Questions

## General Questions

### What is the OBOCar?
The OBOCar is an educational robotics platform designed for learning MicroPython programming with the ESP32 microcontroller.

### What age group is the OBOCar designed for?
The OBOCar is suitable for students from middle school through college, as well as hobbyists and electronics enthusiasts of all ages.

### Can I modify the OBOCar hardware?
Yes! The OBOCar is designed to be extensible. You can add additional sensors, actuators, or other components as needed for your projects.

## Technical Questions

### What is the maximum speed of the OBOCar?
The motors can be controlled with speed values from 0 to 512, with 512 representing the maximum speed.

### How long does the battery last?
Battery life depends on usage, but typically ranges from 1-2 hours of continuous operation with fully charged batteries.

### How to recharge the battery?
The battery is charged overtime while the car is connected to PC.

### Can I connect additional sensors?
Yes, the ESP32 has many available GPIO pins that can be used to connect additional sensors or actuators.

### How accurate are the ultrasonic sensors?
The ultrasonic sensors have a range of approximately 2cm to 400cm with an accuracy of about ±3mm under optimal conditions.

## Programming Questions

### Do I need prior programming experience?
While prior programming experience is helpful, the OBOCar SDK is designed to be accessible to beginners.

### Can I use Arduino IDE instead of Thonny?
The OBOCar SDK is designed for MicroPython, which works best with Thonny or similar MicroPython-focused IDEs. However, you could reprogram the ESP32 with Arduino firmware if you prefer that environment.

### How do I debug my OBOCar code?
Thonny IDE provides a REPL interface that allows you to execute commands interactively and view outputs. You can also use print statements in your code to display values on the console.

### Can I use libraries other than the OBOCar SDK?
Yes, you can use any MicroPython library that's compatible with the ESP32.

## Troubleshooting Questions

### Why aren't my motors moving?
Check battery power, motor connections, and ensure your code is properly controlling the motors. See the [Troubleshooting](Troubleshooting) page for more details.

### Why isn't my OLED display showing anything?
Verify the I2C connections and make sure you're calling `car.OLED.show()` after drawing to the display. See the [Troubleshooting](Troubleshooting) page for more details.

### My code uploads but nothing happens. What's wrong?
Ensure your code is being saved as `boot.py` for automatic execution on startup, or that you're properly importing and calling your functions.