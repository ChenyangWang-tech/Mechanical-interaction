# Final-Term Project: Frog Simulator

**Project Title -** Inclusive Servo motors, distance sensors and air pumps
---

## Overview

### Project Description:  
I have created a fun mechanical and biomimetic project using an air pump with a rudder to simulate a frog that automatically puffs its cheeks and rotates, which combines pneumatic control and mechanical drive techniques to mimic the movements of a frog as it breathes and rotates. The core of the project is to use an air pump to simulate the frog's gills (breathing) and tongue (feeding), and a servo to drive the frog's body to rotate. Below is a detailed description of this project, including the design principle, implementation, key components, and experimental procedure.

---
## Reference

### Original Project:  
[https://www.instructables.com/Harmonograph-1/](https://wiki.cci.arts.ac.uk/books/how-to-guides/page/5v-air-pump-guide)

### Revision:  
At first, when searching for inspiration, I made it clear that I wanted to utilise an air pump, and then began I began to brainstorm ideas for various forms of presentation to make the project innovative and challenging for me. My revisions therefore focused on making the project more interesting, I wanted it to be technically and aesthetically pleasing and to make it easier for individuals from a variety of backgrounds and skill levels to relate to the project, so I chose to modify the technology to achieve a simple simulation of the frog's behaviour.

---
## Supplies & Materials

### Components Used: 
Arduino, ultrasonic range sensors, servo motors, air pumps, relays, buttons, wires, breadboards, power supplies, paper, acrylic, mouldable clay，3d printed shelves

---

## Process

### 1. Simulated frog gills and tongue: Firstly, a hemispherical mould was 3D printed. Inject silicone material into the mould, wait for it to dry and release the hemisphere-shaped film. Subsequently keep testing the size, the degree of expansion and contraction.

* Print out the mould with a 3D printer, pour in the silicone and wait for it to set. Put in a small plastic piece, remove the plastic piece after the silicone has solidified so that I can insert the air tube

![a7f19a042cd04cab6fccd278cdb6f3c](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/ea2126ef-f273-4b82-9d95-511c1b3184ec)

![47dbd59ef37a4ccecb1125468e5cfaf](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/c3512de0-d948-4cc9-acb7-6f50a21ce26a)

![7a70f7f74d8482302ab1f452afb26b6](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/01510def-3104-4120-a339-d63779ae8b13)


* The white paper is first coloured red, then the paper is folded into thin strips and wrapped with clear tape to ensure an airtight seal. One end is also wrapped and the other end is connected to the air tube

![f909f0ed2a77711fbfcb75a8bf4628a](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/bff51f6c-8fca-4e2f-be9a-6836c3d6cbf7)


### 2. Air pump: I learnt how to use an air pump and made a circuit to control the operation of an air pump using a push button. Soldering part of the circuit.

* Testing of continuous suction and discharge using solenoid valves and relays to control the air pump

   ![9ebb6cfd1ffc979fd854ae07012107d](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/727710a4-089d-4b46-ad91-765d3c443fe9)

* Testing the use of a push-button control relay to control the air pump deflation

   ![339ec2f4937100183ad986df8f44c66](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/e588cfbe-8e93-400f-8f66-843f8b177dbf)

* Test for expansion and airtightness
  
https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/98087baa-1ebe-40b3-9d2a-d4849fd083ea

![2a90ccc4bcf914f51506fd1add5e5a1](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/0202fb2b-fcfe-424f-9562-7c2f87c9a406)

* Soldering
![c676fb03ee533547f722ec58a2dd812](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/5838b1e1-4c92-4c45-90f7-49287d9ab64e)


### 3. Frog rotation: The circuit was made to control the servo movement at random angles after sensing a certain distance using ultrasonic sensors.

* Test
  
![bccc3a193dcfa28d6fd869abcd8a7db](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/0bc3630e-3050-425a-898f-7554566feb59)

```
#include <Servo.h>

const int trigPin = 9;
const int echoPin = 10;
const int servoPin = 6;

Servo myServo;

long duration;
int distance;
bool hasMoved = false;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  myServo.attach(servoPin);
  myServo.write(0);
  delay(1000);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.0344 / 2;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  if (distance > 0 && distance <= 30) {
    if (distance < 20 && !hasMoved) {
      int randomAngle = random(0, 180);
      myServo.write(randomAngle);
      Serial.print("Servo moved to: ");
      Serial.println(randomAngle);
      hasMoved = true;
      delay(1000);
    }
  } else if (distance > 30) {
    hasMoved = false;
  }

  delay(200);
}



```

### 4. Making the frog, the turning ruffles and the decorated ruffles: the frog shape and the ruffles base were pinched by hand and left to dry for colouring.

![33112115193424c28b2eef7c50cf4ad](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/aee8c683-f64a-4c14-b8eb-ca89df8c1654)

![bacd4b4dab8e977c25c2df3328724d1](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/8cece7ab-a817-4d33-ae31-35083c178437)

![fa57a02d872c00f8de92d1e34ec16cf](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/ffe30490-f996-4cfc-9acf-6d1ee6bb1efe)

![1b4f714e85ff95c17d7b88bd6eaf243](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/4cb6b052-c4d0-4f5c-86bf-564bdc57f359)

### 5. Make the box: use laser cutting to cut out the box with the components and assemble it.

* Putting the Circuit Together
  
![b249237c7386cb8d29d50ddb4cd2953](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/138628b0-5773-4923-a5b8-6eee7adc815c)

* Laser cutting

![60d8909a930807771799554fb10e831](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/9ff93c50-692c-4cc9-9315-b568bb96b9ee)

* Test
![05152680b9284bacd55cb77b4cb3846](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/2988606d-68d4-4759-8b2f-20954079f81b)

![a7f06cde66ebb4e28d537bb2100712c](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/31362b41-c42f-47d8-9e11-e0efead70554)

* Putting it all together

![67f521b5c71051556aa36c6bed5cf13](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/f5aa8d5c-cda5-439f-880e-dfdf7d6f6878)


---

## Video Demonstration

https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/b9f590f7-2c8b-4ab4-8122-1d1e3959beb4


---

## Final Project Images

1.![091f56fe0419b0336a2f5615937846a](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/1b66f0ef-3ab8-4dee-bbd8-6d57829dd98c)



2.![4ef766d06cb89a3d2235efd6a0ebc91](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/a7411ddd-d4b2-4199-ba0e-7de4e9e786e1)


3.![c1ac58d45b2f0b81473a13a7d5b04ea](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/6a394a7d-48b9-4020-b9cc-5b6dbebf40ca)


4.![c396fe974c0681fef60e8034f76c823](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/1058817d-e630-41e7-927d-223239f7e14d)

5. ![af4a99ccb091090272cad8009d7d07d](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/f7ebeb9c-e513-4c19-b399-61afbe3ea3c2)




---

## Arduino Code

```
#include <Servo.h>

// Define pins
const int trigPin = 9;   // Ultrasonic trigger pin
const int echoPin = 10;  // Ultrasonic echo pin
const int servoPin = 6;  // Servo control pin

Servo myServo;  // Create servo object

long duration;
int distance;
bool hasMoved = false; // Flag to track if servo has moved

// Relay control pins
int relayPin7 = 7;    // Relay module 1 connected to pin 7 (Air pump 1)
int relayPin8 = 8;    // Relay module 2 connected to pin 8 (Air pump 2)
int buttonPin = 2;    // Button connected to pin 2
int buttonState = 0;  // Current button state

unsigned long lastMeasurementTime = 0; // Track measurement time to avoid frequent distance readings
const long measurementInterval = 20; // Measurement interval in ms

void setup() {
  // Initialize serial monitor
  Serial.begin(9600);
  
  // Set up ultrasonic pins
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // Initialize servo
  myServo.attach(servoPin);
  myServo.write(0);  // Initial position is 0 degrees
  delay(100);        // Wait for servo to stabilize

  // Set relay control pins as outputs
  pinMode(relayPin7, OUTPUT);
  pinMode(relayPin8, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);  // Button pin set to input mode with internal pull-up resistor
}

void loop() {
  // Ultrasonic distance measurement every 100ms
  unsigned long currentMillis = millis();
  if (currentMillis - lastMeasurementTime >= measurementInterval) {
    lastMeasurementTime = currentMillis; // Update the time

    // Send ultrasonic trigger pulse
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH); // Send 10us HIGH pulse
    delayMicroseconds(5);
    digitalWrite(trigPin, LOW);

    // Read the echo pulse duration
    duration = pulseIn(echoPin, HIGH);

    // Calculate distance (in centimeters)
    distance = duration * 0.0344 / 2;

    // Print the current distance to serial monitor
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    // Distance detection and servo control
    if (distance > 0 && distance <= 60) {  // If the distance is less than 60 cm
        int randomAngle = random(0, 180);  // Generate a random angle
        myServo.write(randomAngle);  // Move the servo to the random angle

        // Print the servo angle to serial monitor
        Serial.print("Servo moved to: ");
        Serial.println(randomAngle);

        // Mark that the servo has moved
        hasMoved = true;

        // Wait for the servo to finish moving
        delay(10);  // Wait 10ms to avoid excessive servo movement speed
      }
     else {  // If the distance is greater than 60 cm or the servo has already moved
      hasMoved = false;  // Reset the servo movement flag to prepare for the next move
    }
  }
  // Small delay to avoid serial output being too frequent
  delay(500);

  // Check button status and air pump control logic
  buttonState = digitalRead(buttonPin); // Read the button state
  if (buttonState == HIGH) { // If the button is not pressed (high level)
      // Turn on air pump 2, turn off air pump 1
      Serial.println("Stop tongue extension, start cheek inflation");
      digitalWrite(relayPin7, LOW);  // Turn off air pump 1
      digitalWrite(relayPin8, HIGH); // Turn on air pump 2 (start blowing air)
  } else { // If the button is pressed (low level)
      // Turn on air pump 1, turn off air pump 2
      Serial.println("Start tongue extension, stop cheek inflation");
      digitalWrite(relayPin7, HIGH); // Turn on air pump 1 (suction and inflation)
      digitalWrite(relayPin8, LOW);  // Turn off air pump 2
      // Start suction and inflation mode
      delay(3000);  // Suction for 3 seconds
      digitalWrite(relayPin7, LOW); // Turn off air pump 1
      delay(1000);  // Wait for 1 second
      digitalWrite(relayPin7, HIGH); // Turn on air pump 1 for inflation
      delay(2000);  // Inflation for 2 seconds
      digitalWrite(relayPin7, LOW);  // Turn off air pump 1
      delay(1000);  // Wait for 1 second
  }
}

      
```
---

### My Reflections

Firstly, this project took a long time on the design of the circuit and I am very pleased that I was able to have a clear and detailed study on the use of the air pumps. Secondly, I like handcrafts very much, and this time I improved the material of the frog shape compared with the penguin in the middle project, from paper mould to clay mould. This greatly reduces the time of making the modelling, and at the same time, it can better represent the frog's image. I am very satisfied with it. Finally, I tried silicone, which I had not tried before. I recognised the softness and malleability of silicone and I want to apply the same to my future projects.


Critically, I still have areas to improve on. Firstly, in the choice of material for the frog's gills, I had initially been practising and testing the use of silicone. However, the airtightness, expansion and contraction effects did not meet my expectations. The reasons I think may be, firstly, the silicone gel after mixing had air bubbles, which led to poor airtightness of the silicone gel after solidification. Secondly, the solidified silicone is either very thick or very thin there, once inflated it will break. I understand that I can't control the gap between the top and bottom of the mould very well resulting in this.

Secondly, a student gave feedback that it would be better to cut opaque boxes to hide the intricate lines. I think this is also a good suggestion.

Third, malleable clay still has vulnerabilities. The slightly thinner joints of the dried frogs can break off.

Fourthly, in terms of the circuit design, I think it would be better if the gills could be separated from the tongue. For example, in the normal state, the frog keeps its cheeks puffed out. Once I press the button, the frog stops blowing its gills and intermittently tongues out.
