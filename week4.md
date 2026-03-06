# WEEK 4
## Connect your Servo Motor and make it move
```
// Chapter 5 - Motor Control
// Controlling Speed
// By Cornel Amariei for Packt Publishing

// Include the Servo library
#include <Servo.h> 

// Declare the Servo pin
int servoPin = 3;
// Create a servo object
Servo Servo1;

void setup() {
  // We need to attach the servo to the used pin number
  Servo1.attach(servoPin);
}

void loop(){
  // Make servo go to 0 degrees
  Servo1.write(0);
  delay(1000);
  // Make servo go to 90 degrees
  Servo1.write(90);
  delay(1000);
  // Make servo go to 180 degrees
  Servo1.write(180);
  delay(1000);
}

```

https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/83ddbffb-59be-4117-bcc1-9d6b9216b368

## Sensors controlling the servo
```
#include <NewPing.h>

#define trigPin  7
#define echoPin 8
#define maxDistance 400

NewPing sonar( trigPin, echoPin, maxDistance);

void setup() {
  Serial.begin( 9600 );
}

void loop() {
  Serial.println( sonar.ping_cm() );
  delay( 100 );
}
```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/b43bb573-eb64-452e-bde4-fcb6a1cf06c9


## Using a HC-SR04 distance sensor to control LED
```
#include <NewPing.h>

#define trigPin  7
#define echoPin 8
#define maxDistance 400
#define ledPin 9  // 定义灯泡连接的引脚

NewPing sonar(trigPin, echoPin, maxDistance);

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);  // 设置ledPin为输出模式
}

void loop() {
  unsigned int distance = sonar.ping_cm();
  
  if (distance > 0 && distance <= maxDistance) {
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    // 根据距离控制灯泡
    if (distance < 20) {  // 如果距离小于20厘米，点亮灯泡
      digitalWrite(ledPin, HIGH);
    } else {  // 否则，关闭灯泡
      digitalWrite(ledPin, LOW);
    }
  } else {
    Serial.println("Out of range");
    digitalWrite(ledPin, LOW);  // 超出范围时，关闭灯泡
  }

  delay(100);
}

```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/32fc75dd-179d-4d76-a21e-7a3a246fa2fe


## Pulse Width Modulation (PWM)
```
int led = 9;         // the PWM pin the LED is attached to
int brightness = 0;  // how bright the LED is
int fadeAmount = 5;  // how many points to fade the LED by

// the setup routine runs once when you press reset:
void setup() {
  // declare pin 9 to be an output:
  pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  // set the brightness of pin 9:
  analogWrite(led, brightness);

  // change the brightness for next time through the loop:
  brightness = brightness + fadeAmount;

  // reverse the direction of the fading at the ends of the fade:
  if (brightness <= 0 || brightness >= 255) {
    fadeAmount = -fadeAmount;
  }
  // wait for 30 milliseconds to see the dimming effect
  delay(30);
}

```


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/c0a365c4-0975-4a93-a903-f943919c5374



## Motors
```
// give a name to digital pin 2, which has a pushbutton attached
int pushButton = 2;

// the transistor which controls the motor will be attached to digital pin 9
int motorControl = 9;

// the setup routine runs once when you press reset:
void setup() {
  // make the pushbutton's pin an input:
  pinMode(pushButton, INPUT);

  // make the transistor's pin an output:
  pinMode(motorControl, OUTPUT);  
}

// the loop routine runs over and over again forever:
void loop() {

  // read the state of the button and check if it is pressed
  if(digitalRead(pushButton) == HIGH){
    // ramp up the motor speed
    for(int x = 0; x <= 255; x++){
      analogWrite(motorControl, x);
      delay(50);
    }

    // ramp down the motor speed
    for(int x = 255; x >= 0; x--){
      analogWrite(motorControl, x);
      delay(50);
    }    
  }

  delay(1);        // delay in between reads for stability
}
```
![image](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/a9f7f1e1-6799-4786-b438-51a950bc8061)


https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/82ba097c-2495-4a8e-a7ab-dd7f07801716

