## **Ultrasonic Parking Sensor – Project Description**

My project is an **Ultrasonic Parking Sensor** developed using Arduino UNO and an HC-SR04 ultrasonic sensor. The main purpose of this project is to help drivers detect obstacles while parking and avoid collisions.

The system works by sending ultrasonic sound waves from the sensor towards an object. When the sound waves hit an object, they reflect back to the sensor. The HC-SR04 measures the time taken for the sound waves to return, and the Arduino calculates the distance in centimetres using this information.

The Arduino continuously checks the distance and controls the LED and buzzer according to the detected obstacle. When an object comes closer than 30 cm, the LED turns ON and the buzzer produces a warning sound. When the object is 30 cm or farther away, both the LED and buzzer turn OFF.

I created and tested this project using the **Wokwi online simulator**, where I connected the components, wrote the Arduino code and tested the sensor by changing the simulated distance.

**The main objective** of this project is to demonstrate how ultrasonic sensors and Arduino can be used to develop a simple parking assistance system that helps drivers park more safely.
