# Week-3
## Debugging your circuits
![微信图片_20241022210239](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/955092e6-5256-4be6-a353-a15877ee2885)

## DIY Bend Sensor
```
int sensorPin = A0; // Connect your sensor to analog pin A0
int sensorValue;

void setup() {
  Serial.begin(9600);  // Start serial communication
}

void loop() {
  sensorValue = analogRead(sensorPin);  // Read sensor value
  Serial.println(sensorValue);  // Print the value to the serial monitor
  delay(100);  // Short delay between readings
}
```
![08364f743e4b6fcc846f7d50e6bf75e](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/3c6c2ee8-8013-4415-8a14-6a865597754a)

![2ccfe7278c992b5fd0d68593b038e99](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/baf666cd-df0c-411e-832c-6d396b28f22d)

![17abfb80771f318aab37ac173106dda](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/65e5c243-eb56-40b3-b493-db1c6843504b)

![8af76c6ab70ce6293f34b2333803672](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/72db6ced-c519-44bd-8bbb-cf5a83d6d25f)

## Soldering Practice

Level 1:

![ed17fda37c42de1a8c88afe6c650424](https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/d1881a26-93e6-4d40-b7dd-c610b8b2b1bb)

Level 2:
```
/*
  Button

  Turns on and off a light emitting diode(LED) connected to digital pin 13,
  when pressing a pushbutton attached to pin 2.

  The circuit:
  - LED attached from pin 13 to ground through 220 ohm resistor
  - pushbutton attached to pin 2 from +5V
  - 10K resistor attached to pin 2 from ground

  - Note: on most Arduinos there is already an LED on the board
    attached to pin 13.

  created 2005
  by DojoDave <http://www.0j0.org>
  modified 30 Aug 2011
  by Tom Igoe

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/BuiltInExamples/Button
*/

// constants won't change. They're used here to set pin numbers:
const int buttonPin = 12;  // the number of the pushbutton pin
const int ledPin = 13;    // the number of the LED pin

// variables will change:
int buttonState = 0;  // variable for reading the pushbutton status

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT_PULLUP);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }
}

```

https://git.arts.ac.uk/24001444/Creative-Making/assets/1324/cbbaee13-3991-427b-9ca3-3cd0cd35f80c
