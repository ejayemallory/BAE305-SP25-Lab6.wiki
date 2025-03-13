# Laboratory Report for Lab 6 of BAE305 Spring 2025
# Lab 6 – Moving with Purpose: Sensing and Mobility
* By: Emily Mallory

**Submitted 3/12/2025**

# Introduction/Summary
In this lab, we will explore how robots sense their surroundings and move with purpose. We will learn how to use an ultrasonic sensor, which helps detect objects and measure distances using a code written in Arduino. We will also control the robot’s wheels using a motor driver and Arduino code, which allows us to change speed and direction. At the end, we will combine our knowledge from both the sensor and motors to create a robot that will stop its motors when the sensor detects an obstacle within 10 cm.

By the end of this lab, we will write a program that enables the robot to move in different speeds and directions, while avoiding obstacles using a sensor, just like modern cars with automatic braking systems. This will help to understand how sensors and motors work together to make robots smarter and more efficient.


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
Connect the ultrasonic sensor HC-SR04 as shown in Figure 5.

![image](https://github.com/user-attachments/assets/598023bf-cf16-4a5d-a28c-b76149d73f8e)

> Figure 5; Ultrasonic Sensor Connection
 
![image](https://github.com/user-attachments/assets/29f47421-6d56-4432-86c9-4f3fc67e5248)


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

![image](https://github.com/user-attachments/assets/3268e175-dbc6-4c68-a570-dd88d1a8cb81)


> Figure 9; Schematic for Part 2.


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

> Figure 10; 

![image](https://github.com/user-attachments/assets/153b1478-db74-4483-85d0-a36fb98bb190)

> Figure 11; Ruler Test to check accuracy of Ultrasonic Sensor. 

The code allows the sensor to measure how far away an object is, and then a ruler was later used to see how accurate the code is and how accurate the sensor is at detecting objects. As shown by the figures above, the measurements of the ultrasonic sensor and ruler measurements are fairly similar. This will be discussed further in the Discussion portion. 


### Part 2:

### 1. The results obtained for step 2 of this lab are shown with the code below.


```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate



String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction
String speedLevel;
int motorspeed;
/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (true)//digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      speedLevel = Serial.readStringUntil(' ');

      if (speedLevel == "slow") motorspeed=50;
      if (speedLevel == "medium") motorspeed=150;
      if (speedLevel == "fast") motorspeed=255;

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motorspeed);                                //drive the right wheel forward
        leftMotor(motorspeed);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-255);                               //drive the right wheel forward
        leftMotor(-250);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(-255);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

```
> Code 2: Code that allowed us to move a motor at a designated speed. The user could type into the Serial Monitor which direction they wanted the motor to spin and how long they wanted the motor to spin.

### 2. The results obtained for step 3 of this lab are shown with the code below.

```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate



String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction
String speedLevel;
int motorspeed;

const int trigPin = 6;
const int echoPin = 5;

float distanceRead, duration;
/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duration = pulseIn(echoPin, HIGH);
  distanceRead = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distanceRead);
  


 
  
                                                       //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      speedLevel = Serial.readStringUntil(' ');

      if (speedLevel == "slow") motorspeed=50;
      if (speedLevel == "medium") motorspeed=150;
      if (speedLevel == "fast") motorspeed=255;

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                 //drive the left wheel forward
                  
    
       
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(-motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "stop")
      {
        rightMotor(0);
        leftMotor(0);
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed



  
}

```


> Code 3; Program written to control the movement of both motors at three different speeds: slow, medium, and fast. With the PWM, the highest number that can be used was 255. Therefore, that was the fast speed. This allows the user to use the Serial Monitor to determine which direction they wanted the motors to spin, how long they wanted the motors to spin, and how fast they want the motors to spin.

### 3. The results obtained for step 5 of this lab are shown with the code below.


```cpp
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate



String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction
String speedLevel;
int motorspeed;

const int trigPin = 6;
const int echoPin = 5;

float distanceRead, duration;
/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  duration = pulseIn(echoPin, HIGH);
  distanceRead = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distanceRead);
  


 
  
  if (distanceRead > 10)//digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      speedLevel = Serial.readStringUntil(' ');

      if (speedLevel == "slow") motorspeed=50;
      if (speedLevel == "medium") motorspeed=150;
      if (speedLevel == "fast") motorspeed=255;

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                 //drive the left wheel forward
                  
    
       
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(-motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "stop")
      {
        rightMotor(0);
        leftMotor(0);
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed



  
}

```

> Code 4; Code from Step above, but including code from Part 1 involving the Hypersonic Sensor. With this code, a hypersonic sensor was included on the RedBoard to stop the motors from running when the sensor detected an object within 10 cm of the RedBoard. This was done using an if/else statement, where if the Hypersonic sensor distance was greater than 10 cm, the code would run as given. If not, the motors would stop.



# Discussion

**From Part 1 Step 4:**

a. What is the resolution of this sensing system?

The HC-SR04 ultrasonic sensor has a resolution of 0.3 cm (3 mm), meaning that it can detect distance changes as small as 3 mm.

b. Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

After moving 1mm the measured distance with the Hypersonic Sensor and the Arduino code was 6.65 mm. After measuring the distance with the ruler, the distance measured was 6.7 mm. This test was then performed again and the measured distance with the code and sensor was 7.22 mm The value found when distance was measured with ruler was 7.3 mm. The precision of the sensor appears to be within ±0.1 mm to 0.2 mm of the ruler measurement. The small variation suggests that the sensor is relatively accurate but may have some minor inconsistencies due to factors such as angles and ultrasonic wave dispersion.


**From Part 2 Step 3:** 

a. What is the minimum speed number for the motors to move forward?

The minimum PWM value required for the motors to start moving for these motors is around 50 (on a scale of 0 to 255). This is why the minimum value used in the code for the motor to move at a slow speed was set at 50 instead of 0, even though the scale for a PWM goes from 0 to 255.





# Conclusion
In this lab, we learned how to use an ultrasonic sensor to measure distances and prevent a robot from colliding with obstacles. The sensor's accuracy was tested and it was found that could detect small changes in distance. I also worked with a motor driver to control two motors, adjusting their speed and direction using an Arduino. By writing a program, we made the motors move forward, turn, and stop based on sensor input. Finally, the Hypersonic sensor and motors were combined so the robot would automatically stop when an object was less than 10 cm away.

This lab helped to understand how sensors and motors work together in robotics. The skills learned will be useful for building more advanced projects in the future.



