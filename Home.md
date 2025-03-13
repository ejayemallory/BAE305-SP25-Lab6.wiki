# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 – Moving with Purpose: Sensing and Mobility
* By: Emily Mallory

**Submitted 3/12/2025**

# Introduction/Summary
In this lab, we will explore how robots sense their surroundings and move with purpose. We will learn how to use an ultrasonic sensor, which helps detect objects and measure distances—similar to how bats and dolphins use sound waves to navigate. We will also control the robot’s wheels using a motor driver, which allows us to change speed and direction.

By the end of this lab, we will write a program that enables the robot to move while avoiding obstacles, just like modern cars with automatic braking systems. This will help us understand how sensors and motors work together to make robots smarter and more efficient.


# Materials
- A computer running Arduino IDE
- SparkFun Inventor's Kit
- RedBoard
- Ultrasonic Sensor
- Two Motors
- Motor Driver


![image](https://github.com/user-attachments/assets/312c3fe0-8d45-48af-a356-f7febf87c822)

> Figure 1; Computer Running Arduino

![image](https://github.com/user-attachments/assets/dbe200ee-5048-4493-915a-0dc5402b85dc)

> Figure 2; Materials from RedBoard and Ultrasonic Sensor from SparkFun Inventor's Kit

![image](https://github.com/user-attachments/assets/44f95f66-5d55-49ae-b7e2-0ccc3c07d5ae)

> Figure 3: Motor Driver from SparkFun Inventor's kit.

![image](https://github.com/user-attachments/assets/278bfdc1-b4e3-45d4-a150-a13a23cc10c9)

> Figure 4: Two Motors from SparkFun Inventor's Kit.

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.


### Part 1:

### Step 1
Connect the ultrasonic sensor HC-SR04 as shown in Figure 3.

![image](https://github.com/user-attachments/assets/598023bf-cf16-4a5d-a28c-b76149d73f8e)

> Figure 5; Ultrasonic Sensor Connection
 

> Figure 6; Schematic for Step 1

### Step 2
Connect the RedBoard to the computer and start the Arduino IDE on the computer.


### Step 3
Program an algorithm to read the distance from the sensor and send the value over serial communications.

![image](https://github.com/user-attachments/assets/50440eb3-75db-4950-8338-915a9093aa02)

> Figure 7; 


### Step 4
Use the ruler provided to test your algorithm.


### Part 2:

### Step 1
Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure 8.

![image](https://github.com/user-attachments/assets/138010e0-5664-46e8-8680-f570eebd5641)


> Figure 8; Two Motor Connection

![image](https://github.com/user-attachments/assets/265c5df7-62cd-4d3e-948f-99ad18fc5121)


### Step 2
Write a program to control the movement of both motors. 


### Step 3
Insert commands via serial port to move both motors at 3 different speeds (slow, medium, fast). Test the program by making the motors move as if the robot were turning right, turning left, and going backward at any speed.

### Step 4
Include the code from the distance sensor to make the motors stop when the distance measured is less than 10cm. 


# Results

### Part 1:

### 1. The results obtained for part 1 of this lab are shown with the code below.


```cpp
/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 11;
const int echoPin = 12;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}
```

> Code 1; Algorithm to read the distance between an object and the Ultrasonic Sensor.


![image](https://github.com/user-attachments/assets/50440eb3-75db-4950-8338-915a9093aa02)

> Figure 7; 

![image](https://github.com/user-attachments/assets/153b1478-db74-4483-85d0-a36fb98bb190)

> Figure 8; Ruler Test to check accuracy of Ultrasonic Sensor. 

The code allows the sensor to measure how far away an object is, and then a ruler was later used to see how accurate the code is and how accurate the sensor is at detecting objects. As shown by the figures above, the measurements of the ultrasonic sensor and ruler measurements are fairly similar. This will be discussed further in the Discussion portion. 


### Part 2:

### 1. The results obtained for step 1 of this lab are shown in the table below.


> Figure 9; 

### 2. The results obtained for step 2 of this lab are shown in the table below.


> Figure 10;


### 3. The results obtained for step 3 of this lab are shown in the table below.


> Figure 7; 




### 4. The results obtained for step 4 of this lab are shown below.


> Figure 14; 


# Discussion

**From Part 1 Step 4:**

1) What is the resolution of this sensing system?

2) Try to move your obstacle by a millimeter and determine qualitatively how precise it is.



**From Part 2 Step 3:** 

1) What is the minimum speed number for the motors to move forward?




**Further Comments**




# Conclusion




