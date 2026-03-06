# Mid-Term Project: Penguins controlled by servo motors

**Project Title -** Inclusive Servo motors and distance sensors
---

## Overview

### Original Project:  
https://www.instructables.com/Harmonograph-1/

### Project Description:  
The project is to simulate penguin movement using simple materials, responding to distance sensors that detect and react to approaching people, and using servo motors to turn handles.

---
## Revision Overview

### Element Chosen for Revision:  
I chose to change the original shape of the display, using a servo motor to control mechanical rotation.

### Reason for Revision:  
Initially, when looking for inspiration, various mechanics were looked up to make the project innovative and challenging for me. Therefore, my revisions focused on making the project more interesting, hopefully making it technically and aesthetically pleasing, and making it easier for individuals from different backgrounds and skill levels to relate to the project.

---
## Supplies & Materials

### Components Used:  
 Arduino, ultrasonic distance sensor, servo motors, wires, breadboard, power supply, paper， cardboard, spanner
---

## Process

1. I made a simple hand-cranked bird using cardboard, paper and wire for testing. Discovered that I should have used thinner wire and should have calculated the exact length of the traction wire.

https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/4c9c18c8-f06f-4757-8bcc-1fa800eede7c


2. drew out all the appropriate dimensions.

3. I started by screwing out the penguin's movable joints and endoskeleton, using a spanner and wire.
   
![dc6bad91008b52ebe48420af217da17](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/4cc0b17f-022f-4d5f-81c0-aaa90f27ae78)

4. I filled the skeleton with shredded paper pulp and used large pieces of toilet paper to hold the shape in place. The penguin is then carefully shaped and left to dry.

![6b7d0116a9caf069cff4a8a18914001](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/c75323ca-6e83-434d-b9ae-5dc050947bcd)

![bb2c6d991c2df5640e1478365ce850c](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/ae7e1fda-e77f-4b65-a6d5-451bfd96a1d6)

5. I used acrylic paints for the colours.

![0ea8753db93cb67e52da16ca5e10450](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/90d6ba6d-4a25-4aa3-a96f-2b37b2121f41)

 
6. Make a cardboard box of the right size and use a spanner to make a wobbly internal mechanism.

![637fc2c400b29b3d45405ec42ca5212](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/5fc33d3d-3b1a-43e6-956d-98504842c2da)

![3b358fd14d3dfda0c8611e8e7b8b872](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/114ce011-bc96-483c-a292-79e6f4b1a689)

---

## Video Demonstration

https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/ed26ba08-bfbc-47f7-97a2-65e53ffb275e

---

## Final Project Images

1.
![734f79ff1ba4a9231e5967717cfb58f](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/8094b03e-31b4-45cb-97bb-b6e107593a7c)
2.
![b229708b2a0b022a27c184fc0525418](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/8ea1f9f3-90ce-4eb5-a2a6-e2cb40728776)



---

## Arduino Code

```
#include <NewPing.h>
#include <Servo.h>

#define TRIG_PIN 7
#define ECHO_PIN 8
#define MAX_DISTANCE 400
#define SERVO_PIN 9  // 伺服电机连接到D9

NewPing sonar(TRIG_PIN, ECHO_PIN, MAX_DISTANCE);
Servo myServo;

void setup() {
  Serial.begin(9600);
  myServo.attach(SERVO_PIN);
}

void loop() {
  unsigned int distance = sonar.ping_cm();  // 获取距离

  if (distance > 0 && distance <= MAX_DISTANCE) {
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    // 根据距离控制伺服电机
    if (distance < 20) { // 如果距离小于20厘米
      myServo.write(0); // 设置伺服电机以一个方向全速转动
    } else {
      myServo.write(90); // 超过20厘米时，停止伺服电机
    }
  } else {
    Serial.println("Out of range");
  }

  delay(100);
}
```
![5e773890ced67a86536d9358dc2c03e](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/169a884f-4385-4644-922d-3b490d631647)

---

## Design Justification 

Initially I had a plethora of ideas but abandoned them due to issues of limited resources and capacity. Ultimately I chose to respond to the theme of the environment by making movable animals from the environmentally friendly materials I was given. The handmade movable penguin is combined with a rudder so that the penguin will move violently when people approach. The aim is to emphasise the meaning that there should be a proper sense of distance between humans and nature.

## Feedback
### Advice I've received from others

1. There could be a more in-depth theme.
2. I should have fixed the sensor and servo to the carton / mounting the servo in a base.

### My Reflections

1. I would use a more rigid base, perhaps 3D printing to create the base and set up the sensors and servos to hold the mechanism in place.
2. I think I could further decorate the base of the device with a style such as an iceberg or snowy scene to give the viewer a deeper experience.
