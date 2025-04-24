# Hardware

This page provides information about the hardware connections required for the OBOCar SDK.

## Hardware Connections

The OBOCar uses an ESP32 microcontroller connected to various components. Use the following pinout table for reference:

| **Component**                | **ESP32 Pin** | **Details**                  |
| ---------------------------- | ------------- | ---------------------------- |
| **Motor Left (L1)**          | GPIO 5        | Motor left control 1         |
| **Motor Left (L2)**          | GPIO 4        | Motor left control 2         |
| **Motor Right (R1)**         | GPIO 19       | Motor right control 1        |
| **Motor Right (R2)**         | GPIO 18       | Motor right control 2        |
| **Buzzer**                   | GPIO 2        | Sound output                 |
| **OLED SCL**                 | GPIO 22       | I2C clock                    |
| **OLED SDA**                 | GPIO 21       | I2C data                     |
| **Button Left**              | GPIO 17       | Detect left button press     |
| **Button Right**             | GPIO 16       | Detect right button press    |
| **Ultrasonic Trigger Front** | GPIO 32       | Trigger pin for front sensor |
| **Ultrasonic Echo Front**    | GPIO 39       | Echo pin for front sensor    |
| **Ultrasonic Trigger Left**  | GPIO 13       | Trigger pin for left sensor  |
| **Ultrasonic Echo Left**     | GPIO 15       | Echo pin for left sensor     |
| **Ultrasonic Trigger Right** | GPIO 23       | Trigger pin for right sensor |
| **Ultrasonic Echo Right**    | GPIO 36       | Echo pin for right sensor    |

## Circuit Diagram

*Note: Add a circuit diagram here if available*

## Physical Setup

*Note: Add physical setup information and images here if available*