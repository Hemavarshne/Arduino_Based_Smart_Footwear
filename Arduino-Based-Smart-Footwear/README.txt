# Smart Shoe for Blind People Using Arduino UNO

## 1. Project Overview

The Smart Shoe for Blind People is an Arduino-based assistive technology project developed collaboratively to help visually impaired individuals detect nearby obstacles while walking.

The system uses an HC-SR04 ultrasonic sensor to measure the distance between the shoe and nearby objects. When an obstacle is detected within 15 cm, a buzzer produces five beeps to alert the user.

## 2. Project Objectives

- Help visually impaired individuals identify nearby obstacles.
- Improve awareness and safety while walking.
- Develop an affordable assistive technology device.
- Provide audio alerts when obstacles are detected.

## 3. Components Used

- Arduino UNO
- HC-SR04 Ultrasonic Sensor
- 9V Battery
- Buzzer
- Switch
- Jumper Wires

## 4. Technologies Used

- Arduino UNO
- Embedded C/C++ (Arduino programming)
- Ultrasonic sensor technology

## 5. Working Principle

1. The ultrasonic sensor sends ultrasonic waves through its Trigger pin.
2. The waves travel through the air and reflect from nearby objects.
3. The Echo pin receives the reflected waves.
4. Arduino calculates the distance using the time taken by the waves.
5. If an obstacle is detected within 15 cm, the buzzer produces five beeps.
6. The sound alerts the user about the nearby obstacle.

## 6. Pin Connections

| Component | Arduino UNO Pin |
|---|---|
| HC-SR04 TRIG | Digital 9 |
| HC-SR04 ECHO | Digital 8 |
| Buzzer (+) | Digital 13 |
| HC-SR04 VCC | 5V |
| HC-SR04 GND | GND |
| Buzzer (-) | GND |

## 7. Key Features

- Obstacle detection
- Audio-based alerts
- Low-cost components
- Customizable detection distance
- Arduino-based control

## 8. Applications

- Daily navigation
- Indoor obstacle detection
- Navigation in crowded areas
- Educational institutions
- Shopping centers
- Home navigation

## 9. Limitations

- Limited obstacle detection range.
- Weather conditions can affect sensor performance.
- Battery replacement or recharging may be required.
- Noise interference can affect sensor performance.

## 10. Future Improvements

- Add vibration alerts.
- Integrate GPS-based location assistance.
- Use multiple sensors for better obstacle detection.
- Improve the shoe design for comfort and portability.

## 11. Team Collaboration

This project was developed collaboratively. Both team members worked together on the project concept, implementation, testing and documentation.

## 12. Conclusion

The Smart Shoe project demonstrates how Arduino UNO and ultrasonic sensor technology can be used to develop an affordable assistive device. It provides audio alerts when nearby obstacles are detected, helping visually impaired individuals become more aware of their surroundings.

## 13. Project Credits

Developed as a collaborative academic project.

**Team Members:**
- [Your Name]
- [Friend's Name]