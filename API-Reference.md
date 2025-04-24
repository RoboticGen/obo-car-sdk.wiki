# API Reference

This page documents the complete API for the OBOCar SDK, detailing all available methods and their parameters.

## Core Class

### OBOCar

Main class for controlling all OBOCar functions.

```python
car = OBOCar()
```

## Motor Control Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `move_forward(speed)` | `speed` (int, 0-512) | Moves the car forward at specified speed |
| `move_backward(speed)` | `speed` (int, 0-512) | Moves the car backward at specified speed |
| `turn_left(speed)` | `speed` (int, 0-512) | Rotates the car left at specified speed |
| `turn_right(speed)` | `speed` (int, 0-512) | Rotates the car right at specified speed |
| `stop()` | None | Stops all motors |

## Buzzer Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `beep(freq, duration)` | `freq` (int, Hz), `duration` (float, seconds) | Generates a tone at specified frequency for specified duration |
| `start_tone()` | None | Plays a predefined startup sequence |

## OLED Display Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `display(text, x, y)` | `text` (str), `x` (int), `y` (int) | Displays text at the specified coordinates |
| `OLED.fill(color)` | `color` (int, 0 or 1) | Fills the entire display with the specified color |
| `OLED.show()` | None | Updates the display with current buffer contents |

## Button Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `is_buttonL_pressed()` | None | Returns `True` if left button is pressed, otherwise `False` |
| `is_buttonR_pressed()` | None | Returns `True` if right button is pressed, otherwise `False` |

## Ultrasonic Sensor Methods

| Method | Parameters | Description |
|--------|------------|-------------|
| `get_front_distance()` | None | Returns distance (in cm) from front sensor |
| `get_left_distance()` | None | Returns distance (in cm) from left sensor |
| `get_right_distance()` | None | Returns distance (in cm) from right sensor |

## Advanced Usage

### Direct Pin Access

You can directly access the underlying pin objects if needed for custom functionality:

```python
# Example: Manually control left motor
car.motorL1.duty(512)  # Set duty cycle directly
car.motorL2.duty(0)
```

### Custom OLED Graphics

For advanced display usage, access the underlying framebuffer:

```python
# Draw a pixel at position (10, 20)
car.OLED.pixel(10, 20, 1)
car.OLED.show()
```