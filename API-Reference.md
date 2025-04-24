<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here are the markdown files for the sections you requested:</p>
<h2>API Reference Page Markdown:</h2>
<pre><code class="language-markdown"># API Reference

This page documents the complete API for the OBOCar SDK, detailing all available methods and their parameters.

## Core Class

### OBOCar

Main class for controlling all OBOCar functions.

```python
car = OBOCar()
</code></pre>
<h2>Motor Control Methods</h2>

Method | Parameters | Description
-- | -- | --
move_forward(speed) | speed (int, 0-512) | Moves the car forward at specified speed
move_backward(speed) | speed (int, 0-512) | Moves the car backward at specified speed
turn_left(speed) | speed (int, 0-512) | Rotates the car left at specified speed
turn_right(speed) | speed (int, 0-512) | Rotates the car right at specified speed
stop() | None | Stops all motors


<h2>Advanced Usage</h2>
<h3>Direct Pin Access</h3>
<p>You can directly access the underlying pin objects if needed for custom functionality:</p>
<pre><code class="language-python"># Example: Manually control left motor
car.motorL1.duty(512)  # Set duty cycle directly
car.motorL2.duty(0)
</code></pre>
<h3>Custom OLED Graphics</h3>
<p>For advanced display usage, access the underlying framebuffer:</p>
<pre><code class="language-python"># Draw a pixel at position (10, 20)
car.OLED.pixel(10, 20, 1)
car.OLED.show()
</code></pre>
<pre><code>
## FAQ Page Markdown:

```markdown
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

### Can I use rechargeable batteries?
Yes, rechargeable batteries are recommended for the OBOCar.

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
</code></pre>
<h2>Contributing Page Markdown:</h2>
<pre><code class="language-markdown"># Contributing

We welcome contributions to the OBOCar SDK! Whether you're fixing bugs, improving documentation, or adding new features, your help is appreciated.

## Ways to Contribute

- **Code Contributions**: Bug fixes, performance improvements, or new features
- **Documentation**: Improvements to guides, examples, or API documentation
- **Examples**: New example programs demonstrating how to use the OBOCar
- **Bug Reports**: Report issues you encounter
- **Feature Requests**: Suggest new capabilities or improvements

## Getting Started

1. **Fork the Repository**: Create your own fork of the OBOCar SDK repository
2. **Create a Branch**: Make your changes in a new branch
3. **Make Changes**: Implement your bug fix or feature
4. **Test Your Changes**: Ensure your changes work as expected
5. **Submit a Pull Request**: Open a PR with a clear description of your changes

## Development Guidelines

### Code Style

- Follow PEP 8 style guidelines for Python code
- Use meaningful variable and function names
- Add comments for complex logic
- Keep functions small and focused on a single task

### Documentation

- Update documentation to reflect your changes
- Document new functions, classes, and methods
- Include usage examples for new features

### Testing

- Test your changes on an actual OBOCar if possible
- Include test cases or examples demonstrating the functionality

## Pull Request Process

1. Update the README.md and documentation with details of changes if applicable
2. Your PR will be reviewed by the maintainers
3. Address any feedback or requested changes
4. Once approved, your changes will be merged

## Code of Conduct

- Be respectful and inclusive in your communication
- Provide constructive feedback
- Help others in the community when you can

Thank you for contributing to the OBOCar SDK!
</code></pre>
<h2>Project Roadmap Page Markdown:</h2>
<pre><code class="language-markdown"># Project Roadmap

This page outlines the planned development for the OBOCar SDK.

## Current Release (v1.0)

- Basic motor control functionality
- OLED display support
- Ultrasonic sensor integration
- Button input detection
- Buzzer sound generation

## Short-Term Goals (v1.1)

- Enhanced OLED graphics library
  - More drawing primitives (circles, rectangles, etc.)
  - Better text rendering options
- Improved motion control
  - Gradual acceleration/deceleration
  - Precise rotation control
- Power management features
  - Battery level monitoring
  - Low power mode
- Bluetooth remote control capability

## Medium-Term Goals (v1.2)

- Web-based programming interface
- Machine learning capabilities
  - Simple obstacle pattern recognition
  - Basic voice command recognition
- Additional sensor support
  - Line following sensors
  - Light sensors
  - Temperature/humidity sensors
- Communication between multiple OBOCars

## Long-Term Vision

- Autonomous navigation capabilities
- Computer vision integration (with additional camera module)
- IoT connectivity and cloud integration
- Mobile app for remote control and programming
- Educational curriculum development
  - Structured learning paths
  - Classroom activity guides
  - Project-based learning modules

## Community Suggestions

We welcome community input on the roadmap! If you have suggestions for features or improvements, please:

1. Open an issue on GitHub with the "enhancement" label
2. Describe your proposed feature and its benefits
3. Indicate if you're interested in implementing it yourself

Project priorities may shift based on community needs and contributor availability.
</code></pre>
<h2>Footer Markdown:</h2>
<pre><code class="language-markdown">---

# Footer

## About OBOCar

OBOCar is an educational robotics platform designed to make learning programming and electronics accessible and fun. 

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For questions, support, or feedback:
- GitHub Issues: Please use our issues page for bugs and feature requests
- Email: support@obocar.example.com
- Website: [www.obocar-project.example.com](http://www.obocar-project.example.com)

## Acknowledgments

- Thanks to all [contributors](https://github.com/RoboticGen/obo-car-sdk/graphs/contributors)
- Special thanks to the MicroPython community
- ESP32 documentation and community
- All early testers and educational partners

© 2025 RoboticGen. All Rights Reserved.
</code></pre>
<p>These pages complete your GitHub Wiki structure with additional resources, community information, and a footer that can be included at the bottom of all your main pages for consistent information and navigation.</p></body></html><!--EndFragment-->
</body>
</html>