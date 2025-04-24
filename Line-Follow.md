# Line Following Project

This project demonstrates how to create a line-following robot using the OBOCar with IR sensors and PID control.

## Project Overview

The line follower project uses infrared (IR) sensors to detect a line on the ground and implements a PID (Proportional-Integral-Derivative) control algorithm to keep the robot following the line smoothly.

## Required Components

- OBOCar robot kit
- IR sensor array (6 sensors)
- MicroPython-compatible IDE (e.g., Thonny)

## Implementation Steps

### Step 1: Add IR Sensor Classes to Library

First, add the following classes to your OBOCar library. Copy these at the end of the library:

```python
# ============================
# IR Sensor Reader Class
# ============================

class IRSensorReader:
    """
    Reads values from IR sensors and displays them.
    """
    def __init__(self, sensor_pins = {'IR1': 12, 'IR2': 14, 'IR3': 27, 'IR4': 26, 'IR5': 25, 'IR6': 33}):
        """
        sensor_pins: Dictionary with sensor names as keys and GPIO pins as values.
        Example: {'IR1': 34, 'IR2': 35, 'IR3': 32, 'IR4': 33, 'IR5': 25, 'IR6': 26}
        """
        self.sensors = {name: ADC(Pin(pin)) for name, pin in sensor_pins.items()}

    def read_values(self):
        """
        Reads raw analog values from all IR sensors.
        Returns a dictionary with sensor names as keys and their raw analog values.
        """
        return {name: sensor.read() for name, sensor in self.sensors.items()}

    def display_values(self, oled, x=0, y=0):
        """
        Displays sensor values on the OLED.
        oled: SSD1306 object for the display.
        x, y: Starting position for the display text.
        """
        if oled:
            values = self.read_values()
            oled.fill(0)  # Clear the display
            oled.text(f"IR1: {values[0]}", 0, 0)
            oled.text(f"IR2: {values[1]}", 0, 10)
            oled.text(f"IR3: {values[2]}", 0, 20)
            oled.text(f"IR4: {values[3]}", 0, 30)
            oled.text(f"IR5: {values[4]}", 0, 40)
            oled.text(f"IR6: {values[5]}", 0, 50)
            oled.show()

# ============================
# IR Sensor Calibrator Class
# ============================

class IRSensorCalibrator:
    """
    Handles calibration of IR sensors.
    """
    def __init__(self, sensor_reader):
        """
        sensor_reader: IRSensorReader object.
        """
        self.sensor_reader = sensor_reader
        self.min_values = {sensor: 4095 for sensor in self.sensor_reader.sensors}
        self.max_values = {sensor: 0 for sensor in self.sensor_reader.sensors}

    def calibrate(self, oled, duration=5):
        """
        Calibrates the sensors over a specified duration.
        oled: SSD1306 object for displaying progress.
        duration: Time in seconds to perform calibration.
        """
        # Display calibration start
        oled.fill(0)
        oled.text("Calibrating...", 0, 20, 1)
        oled.show()
    
        # Calibration process
        start_time = time.time()
        while time.time() - start_time < duration:
            raw_values = self.sensor_reader.read_values()
            for sensor, value in raw_values.items():
                self.min_values[sensor] = min(self.min_values[sensor], value)
                self.max_values[sensor] = max(self.max_values[sensor], value)
        print(self.max_values,self.min_values)
        # Display calibration done with values
        oled.fill(0)
        oled.text(f"IR1: {self.min_values['IR1'],self.max_values['IR1']}", 0, 0)
        oled.text(f"IR2: {self.min_values['IR2'],self.max_values['IR2']}", 0, 10)
        oled.text(f"IR3: {self.min_values['IR3'],self.max_values['IR3']}", 0, 20)
        oled.text(f"IR4: {self.min_values['IR4'],self.max_values['IR4']}", 0, 30)
        oled.text(f"IR5: {self.min_values['IR5'],self.max_values['IR5']}", 0, 40)
        oled.text(f"IR6: {self.min_values['IR6'],self.max_values['IR6']}", 0, 50)
        oled.show()

    def get_calibration_data(self):
        """
        Returns the min and max values for each sensor.
        """
        return self.min_values, self.max_values


# ============================
# IR Sensor Digitalizer Class
# ============================

class IRSensorDigitalizer:
    """
    Digitalizes and displays IR sensor values.
    """
    def __init__(self, sensor_reader, calibrator):
        """
        sensor_reader: IRSensorReader object.
        calibrator: IRSensorCalibrator object.
        """
        self.sensor_reader = sensor_reader
        self.calibrator = calibrator

    def digitalize_values(self):
        """
        Converts raw sensor values into digital (0 or 1) based on calibration.
        Returns a dictionary with sensor names as keys and digital values as 0 or 1.
        """
        raw_values = self.sensor_reader.read_values()
        digital_values = {}
        for sensor, value in raw_values.items():
            threshold = (self.calibrator.min_values[sensor] + self.calibrator.max_values[sensor]) // 2
            digital_values[sensor] = 1 if value < threshold else 0
        print(digital_values)
        return digital_values

    def display_digital_values(self, oled, x=0, y=0):
        """
        Displays digital values on the OLED.
        oled: SSD1306 object for the display.
        x, y: Starting position for the display text.
        """
        if oled:
            digital_values = self.digitalize_values()
            oled.fill(0)  # Clear the display
            
            for idx, (sensor, value) in enumerate(sorted(digital_values.items())):
                oled.text(f"{sensor}: {value}", x, y + idx * 10, 1)
            oled.show()
```

### Step 2: Create the PID Controller

Create a file named `pid.py` with the following code:

```python
from obocar import OBOCar
from ir_sensors import IRSensorDigitalizer, IRSensorReader, IRSensorCalibrator

class PIDRunner:
    """
    Implements PID control logic for the robot.
    """   
    def __init__(self, digitalizer=IRSensorDigitalizer(sensor_reader=IRSensorReader(), calibrator=IRSensorCalibrator(sensor_reader=IRSensorReader())), kp=10.0, ki=0.0, kd=1.0, base_motor_speed=300):
        """
        digitalizer: IRSensorDigitalizer object to retrieve digital IR values.
        car: OBOCar object to control motor speeds.
        kp, ki, kd: PID control coefficients.
        base_motor_speed: Base speed for both motors.
        """
        self.digitalizer = digitalizer
        self.car = OBOCar()
        self.kp = kp
        self.ki = ki
        self.kd = kd
        self.base_motor_speed = base_motor_speed
        self.prev_error = 0
        self.iTerm = 0
        
    def calculate_error(self):
        """
        Calculates the positional error using digital IR values.
        """
        digital_values = self.digitalizer.digitalize_values()
        weights = [-16, -6, -3, 3, 6, 16]  # Adjusted for 6 sensors        
        error = digital_values['IR1'] * weights[0] + digital_values['IR2'] * weights[1] + digital_values['IR3'] * weights[2] + digital_values['IR4'] * weights[3] + digital_values['IR5'] * weights[4] + digital_values['IR6'] * weights[5]
        return error
        
    def run_pid(self):
        """
        Executes one cycle of PID control.
        Uses the OBOCar methods to set motor speeds.
        """
        error = self.calculate_error()
        # PID terms
        pTerm = error * self.kp
        dTerm = (error - self.prev_error) * self.kd
        self.iTerm += error * self.ki
        if self.iTerm > 0:
            self.iTerm = min(self.iTerm, 250)
        else:
            self.iTerm = max(self.iTerm, -250)
            
        pid_value = pTerm + dTerm + self.iTerm
        
        # Calculate motor speeds
        left_speed = int(self.base_motor_speed + pid_value)
        right_speed = int(self.base_motor_speed - pid_value)
        
        # Apply motor speeds using the OBOCar motor control methods
        self.car.left_motor_forward(left_speed)
        self.car.right_motor_forward(right_speed)
        
        # Update previous error
        self.prev_error = error
```

### Step 3: Create the Main Program 

Use this as your `boot.py`:

```python
from machine import Pin
import time
from obocar import OBOCar
from ir_sensors import IRSensorDigitalizer, IRSensorReader, IRSensorCalibrator
from pid import PIDRunner
import framebuf


# Initialize the OBOCar
car = OBOCar()

# Initialize IR Sensor Reader
ir_reader = IRSensorReader()

# Initialize IR Sensor Calibrator
ir_calibrator = IRSensorCalibrator(sensor_reader=ir_reader)

# Initialize IR Sensor Digitalizer
ir_digitalizer = IRSensorDigitalizer(sensor_reader=ir_reader, calibrator=ir_calibrator)

# Initialize PID Runner
pid_runner = PIDRunner(kp=18, ki=0.02, kd=15, base_motor_speed=300)

roboticgen_logo = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x0f\x80\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x0f\xf8\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x07\xfc\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x078\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x03\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\xff\x80\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x0f\xff\x80\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00~\xff\xc0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x03\xc0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00`\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00`\x00\x00\x06\x03\x80\x00\x00\x00\x00\x00\x00\x07\xfc\x00\x00\xf0\x00\x00\x0e\x07\x80\x00\x0f\x80\x00\x00\x00\x07\xfe\x00\x00p\x00\x00\x0e\x07\x80\x00?\xe0\x00\x00\x00\x07\xff\x00\x00p\x00\x00\x0e\x03\x00\x00\x7f\xe0\x00\x00\x00\x07\x07\x80\x00`\x00\x00\x0e\x00\x00\x00\xf0`\x00\x00\x00\x07\x03\x83\xf0\x7f\xc0~\x1f\xf3\x87\xe1\xe0\x00|\x07\xc0\x07\x01\xc7\xf8\x7f\xe0\xff\x1f\xf3\x8f\xf9\xc0\x01\xff?\xe0\x07\x01\xcf\xfc\x7f\xf1\xff\x9f\xf3\x9f\xf9\xc0\x01\xef?\xf0\x07\x01\xde\x1exs\xc3\x8e\x03\x9c1\x80\x03\x8e<p\x07\x03\x9c\x0eps\x81\xce\x03\x9c\x01\x80s\x9e88\x07\x8f\x9c\xcew;\x99\xce\x03\xb8\x01\xc0s\x1c88\x07\xff\x1c\xcec3\x99\xce\x03\xb8\x01\xc0s888\x07\xfe\x1c\x0eps\x81\xce\x03\xbc\x01\xe0s\xf088\x07\xfe\x1e\x1cx\xf3\xc3\x87\x03\x9e0\xf0s\xe288\x07\x0e\x0f\xfc?\xf1\xff\x87\xf3\x9f\xf8\x7f\xf1\xff88\x07\x07\x07\xf8?\xe0\xff\x03\xf3\x8f\xf8?\xe0\xff88\x07\x07\x03\xf0\x0f\x80~\x01\xf3\x83\xe0\x1f\xc0|\x180\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00')
obocar_logo = bytearray(b'\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00<\x00\x7f\x06\x00\x0f\x80\x00\x01\xe0\x00\x1c\x0f\xfe\x00\x01\xff\x80~\x07\x00\x7f\xe0\x00\x0f\xfc\x00\x1c\x0f\xff\x80\x03\x00\xc0`\x01\x80\xe00\x00\x18\x06\x004\x00\x00\xc0\x06\x00``\x00\x81\x80\x18\x000\x03\x00&\x00\x00`\x0c\x000`\x00\xc3\x00\x0c\x00`\x01\x80b\x00\x00 \x08\x00\x10`\x00\xc2\x00\x06\x10@\x00\xc0C\x00\x000\x18\x00\x18`\x00\xc6\x00\x02\x00\xc0\x00\x00\xc1\x00\x000\x108\x08`\x01\x86\x00\x02\x00\x80\x00\x00\x81\x80\x000\x10|\x08`\x03\x84\x00\x03\x00\x80\x00\x01\x80\x80\x000\x10~\x08`?\x04\x00\x03\x00\x80\x00\x01\x80\xc0\x000\x10|\x08`\x03\x04\x00\x03\x00\x80\x00\x01\x00\xc0\x00\x00\x10<\x08`\x01\x86\x00\x02\x00\x80\x00\x03\x00@\xc0\x00\x10\x18\x18`\x00\x86\x00\x02\x00\xc0\x00\x02\x00``\x00\x18\x00\x18`\x00\xc2\x00\x06\x10@\x00\x86\x00 8\x00\x0c\x030`\x00\xc3\x00\x04\x10`\x01\x84\x000\x1c\x00\x04\x00``\x00\xc1\x80\x0c\x000\x01\x0c\x00\x10\x06\x00\x07\x00\xc0`\x01\x80\xc08\x00\x18\x07\x0c\x00\x18\x03\x00\x01\xc3\x80`\x03\x00p\xf0\x00\x0e\x1c\x08\x00\x08\x01\x80\x00~\x00`>\x00\x1f\xc0\x00\x03\xf0\x18\x00\x0c\x00\xe0\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00')
fb = framebuf.FrameBuffer(roboticgen_logo, 128, 33, framebuf.MONO_HLSB)
car.OLED.framebuf.blit(fb, 0, 14)
car.OLED.show()

car.start_tone()

fb = framebuf.FrameBuffer(obocar_logo, 128, 25, framebuf.MONO_HLSB)
car.OLED.fill(0)
car.OLED.framebuf.blit(fb, 0, 20)
car.OLED.show()


try:
    l_button_processed = False
    r_button_active = False
    while True:
        # Handle left button press for calibration
        if car.is_buttonL_pressed() and not l_button_processed:
            l_button_processed = True  # Mark the button as processed

            ir_calibrator.calibrate(oled=car.OLED, duration=5)
            time.sleep(0.5)

        if not car.is_buttonL_pressed():
            l_button_processed = False  # Reset the flag when button is released

        # Handle right button press for displaying digitalized values
        if car.is_buttonR_pressed():
            car.OLED.fill(0)
            car.OLED.text("Running", 0, 20)
            car.OLED.show()
            r_button_active = True  # Activate continuous display
        
        if r_button_active:
            # Continuously display digitalized values if activated
            ir_digitalizer.display_digital_values(oled=car.OLED, x=0, y=0)
            
            # Run PID control
            pid_runner.run_pid()
         
except KeyboardInterrupt:
    print("Stopping the car.")
    car.stop()  # Ensure the car stops when interrupted
```

## How It Works

### IR Sensor System
The project uses a 6-sensor IR array to detect line position:
- `IRSensorReader` - Reads raw analog values from IR sensors
- `IRSensorCalibrator` - Calibrates sensors to adjust for varying lighting conditions
- `IRSensorDigitalizer` - Converts analog readings to digital values (1 for line detection, 0 for no line)

### PID Control
The `PIDRunner` class implements PID control:
- **Proportional (P)**: Adjusts motor speeds in proportion to how far the car is from the center of the line
- **Integral (I)**: Accumulates error over time to eliminate steady-state error
- **Derivative (D)**: Dampens oscillations by considering the rate of change of error

### User Interface
- **Left Button**: When pressed, starts sensor calibration
- **Right Button**: When pressed, starts the line following program

## Adjusting Parameters

For best performance, you may need to adjust the PID parameters based on your specific track:

```python
pid_runner = PIDRunner(kp=18, ki=0.02, kd=15, base_motor_speed=300)
```

- Increase `kp` for more aggressive corrections
- Increase `ki` to better handle constant offsets and curves
- Increase `kd` to reduce oscillations
- Adjust `base_motor_speed` for overall speed (start lower on challenging tracks)

## Project Extensions

Here are some ways you could extend this project:
- Add obstacle detection using ultrasonic sensors
- Implement different driving modes using the buttons
- Create a track mapping feature that records the path
- Add an intersection detection and navigation system
- Implement speed control based on track complexity

## Troubleshooting

- **Robot doesn't follow the line**: Check your IR sensor calibration and PID parameters
- **Robot moves erratically**: Try reducing the PID parameters, especially kp and kd
- **Sensors not detecting properly**: Adjust the height of sensors or recalibrate under the current lighting conditions
- **Motors not responding**: Check connections and battery level