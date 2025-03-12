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



> Figure 1; Computer Running Arduino


> Figure 2; Materials from SparkFun Inventor's Kit



# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.


### Part 1:

### Step 1
Connect the ultrasonic sensor HC-SR04 as shown in Figure ___.


> Figure __; 
 
> Figure __; Schematic for Step 1

### Step 2
Connect the RedBoard to the computer and start the Arduino IDE on the computer.


### Step 3
Program an algorithm to read the distance from the sensor and send the value over serial communications.


> Figure 7; Schematic for Step 3

### Step 4
Use the ruler provided to test your algorithm.


> Figure 8; Schematic for Step 4

### Part 2:

### Step 1
Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure ___ .


> Figure __; Two Motor Connection

### Step 2
Write a program to control the movement of both motors. 


### Step 3
Insert commands via serial port to move both motors at 3 different speeds (slow, medium, fast). Test the program by making the motors move as if the robot were turning right, turning left, and going backward at any speed.


### Step 4
Include the code from the distance sensor to make the motors stop when the distance measured is less than 10cm. 


# Results

### 1. The results obtained for step 1 of this lab are shown in the table below.


> Figure 9; 

### 2. The results obtained for step 2 of this lab are shown in the table below.


> Figure 10;


### 3. The results obtained for step 3 of this lab are shown in the table below.


> Figure 11;


> Figure 12; 



### 4. The results obtained for step 4 of this lab are shown below.


>Figure 13; 


> Figure 14; 




# Discussion

**From Part 1 Step 4:**

1) What is the resolution of this sensing system?

2) Try to move your obstacle by a millimeter and determine qualitatively how precise it is.



**From Part 2 Step 3:** 

1) What is the minimum speed number for the motors to move forward?




**Further Comments**




# Conclusion




