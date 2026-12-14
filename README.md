# Arduino Automatic Pet Feeder
An Arduino-based automatic pet feeder designed to provide a reliable, customizable, and user-friendly feeding experience through the integration of hardware, software, IoT connectivity, and mechanical components.
Project Overview
This project was developed as part of the Embedded Systems course (ECE 5731) at Oakland University. The objective was to design and develop a fully functional automatic pet feeder capable of dispensing food based on user-defined feeding schedules and portion sizes.
The system integrates an Arduino microcontroller, mobile application, IR remote control, food detection sensors, and a custom-designed 3D-printed housing.

#Key Features
- Automated food dispensing based on customizable feeding schedules
- User-adjustable food portion sizes
- Remote monitoring and control through Arduino IoT Cloud
- Local control through an IR remote and LCD interface
- Seamless switching between mobile app and remote-control interfaces
- Real-time clock for accurate feeding schedule management
- Food-remnant detection within the feeding bowl
- Custom 3D-printed housing and dispensing mechanism
Hardware Components
Component	Function
Arduino UNO R4 WiFi	Central system controller and IoT connectivity
Real-Time Clock (RTC)	Timekeeping and feeding schedule management
LCD Display	Local user interface and system feedback
IR Receiver and Remote	Local system control
Dispensing Motor	Automated food dispensing
Load Cell	Food weight measurement
HX711 Amplifier	Load cell signal processing
3D-Printed Housing	Mechanical assembly and component integration

Software & Technologies

- Arduino IDE
- C/C++
- Arduino IoT Cloud
- Arduino IoT Remote mobile application
- Embedded system programming
- Sensor calibration and signal processing
- 3D modeling and additive manufacturing
System Architecture
The Arduino serves as the central controller, processing user inputs from both the mobile application and IR remote while monitoring sensor feedback and managing the food dispensing mechanism.
The system uses real-time clock information to execute scheduled feeding events and load cell measurements to monitor food within the feeding bowl.
Final Product
The completed system integrates the electrical components, software functionality, and mechanical dispensing mechanism into a custom 3D-printed housing.
Testing & Results
All original project design targets were successfully achieved through functional testing and system validation.
Testing focused on:

- Feeding schedule timing accuracy
- Repeated feeding cycle reliability
- Food-remnant detection accuracy
- User interface functionality
- Food portion consistency
- System recovery following power interruptions
Additionally, mobile app functionality was successfully integrated, providing users with an alternative method of monitoring and controlling the feeder.
Challenges & Lessons Learned
Throughout development, several technical challenges were encountered, including:

- Synchronizing mobile app and IR remote-control functionality
- Calibrating the load cell for reliable food weight measurements
- Optimizing motor speed and activation duration
- Preventing food buildup at the dispensing outlet
- Integrating electrical and mechanical components within the 3D-printed housing
The project provided valuable hands-on experience in embedded systems development, debugging, sensor calibration, IoT integration, and multidisciplinary system integration.
Future Improvements

- Refine the 3D-printed housing to improve component fitment and assembly.
- Implement a hopper food-level detection system to notify users when refilling is required.
- Improve Wi-Fi connectivity and overall system reliability.
- Further optimize the food dispensing mechanism.
Project Resources

- Source Code
- Final Project Demonstration Video
- Final Project Presentation
- Final Technical Report
- System Architecture and Wiring Diagrams
- 3D Model Files
Authors

- Filip Vucak
- Zachary Fox
