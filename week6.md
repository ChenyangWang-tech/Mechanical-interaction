# Week 6

### Part 1: Tone Library

### 1
```
/*

  Melody

  Plays a melody

  circuit:

  - 8 ohm speaker on digital pin 8

  created 21 Jan 2010

  modified 30 Aug 2011

  by Tom Igoe

  This example code is in the public domain.

  https://www.arduino.cc/en/Tutorial/Tone

*/

#include "pitches.h"

// notes in the melody:
int melody[] = {

  NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4
};

// note durations: 4 = quarter note, 8 = eighth note, etc.:
int noteDurations[] = {

  4, 8, 8, 4, 4, 4, 4, 4
};

void setup() {

  // iterate over the notes of the melody:

  for (int thisNote = 0; thisNote < 8; thisNote++) {

    // to calculate the note duration, take one second divided by the note type.

    //e.g. quarter note = 1000 / 4, eighth note = 1000/8, etc.

    int noteDuration = 1000 / noteDurations[thisNote];

    tone(8, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.

    // the note's duration + 30% seems to work well:

    int pauseBetweenNotes = noteDuration * 1.30;

    delay(pauseBetweenNotes);

    // stop the tone playing:

    noTone(8);

  }
}

void loop() {

  // no need to repeat the melody.
}
```

https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/88e69724-e2ae-48d6-8b61-9a354b3f9a3b

### 2
```

// C++ code
//
/*
  Keyboard

  Plays a pitch that changes based on a changing
  input circuit:
  * 3 pushbuttons from +5V to analog in 0 through
  3
  * 3 10K resistors from analog in 0 through 3 to
  ground
  * 8-ohm speaker on digital pin 8
*/

int pos = 0;

void setup()
{
  pinMode(A0, INPUT);
  pinMode(8, OUTPUT);
  pinMode(A1, INPUT);
  pinMode(A2, INPUT);
}

void loop()
{
  // if button press on A0 is detected
  if (digitalRead(A0) == HIGH) {
	tone(8, 440, 100); // play tone 57 (A4 = 440 Hz)
  }
  // if button press on A1 is detected
  if (digitalRead(A1) == HIGH) {
	tone(8, 494, 100); // play tone 59 (B4 = 494 Hz)
  }
  // if button press on A0 is detected
  if (digitalRead(A2) == HIGH) {
	tone(8, 523, 100); // play tone 60 (C5 = 523 Hz)
  }
  delay(10); // Delay a little bit to improve simulation performance
}


```


https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/cb2b3c57-9d3f-401a-ad61-fc762e26a767

### 3
```
//
/*
  Pitch follower

  Plays a pitch that changes based on a changing
  analog input

  circuit:
  * 8-ohm speaker on digital pin 9
  * photoresistor on analog 0 to 5V
  * 4.7K resistor on analog 0 to ground

  created 21 Jan 2010
  modified 31 May 2012  by Tom Igoe, with
  suggestion from Michael Flynn

  This example code is in the public domain.
  http://www.arduino.cc/en/Tutorial/Tone2
*/

int sensorReading = 0;

void setup()
{
  pinMode(A0, INPUT);
  Serial.begin(9600);
  pinMode(9, OUTPUT);
}

void loop()
{
  // read the sensor
  sensorReading = analogRead(A0);
  // print the sensor reading so you know its range
  Serial.println(sensorReading);
  // map the sensor reading to a range for the
  // speaker
  tone(9, 440 * pow(2.0, (constrain(int(map(sensorReading, 0, 1023, 36, 84)), 35, 127) - 57) / 12.0), 1000);
  delay(10); // Delay a little bit to improve simulation performance
}
```


https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/e469186e-60cb-40d9-a72b-0f5287e8a1c7


---

# PART2 touch-and-sound
## Hook up your MPR121 and test it
```
/*

PINS (leonardo):

Board > MPR121

5V > VIN
GND > GND
DIGITAL 2 > SDA
DIGITAL 3 > SCL

After setting up or adding any new connections to the MPR121's pins RESET!!! the arduino or it won't work

For the potentiometer as a MIDI CC control connect 5V and ground then center wiper pin to A0 on board.

*/
#include <Control_Surface.h>
#include <Adafruit_MPR121.h>

//set midi mode (USB)
USBMIDI_Interface midi;

//Bit value vars for midi output
#ifndef _BV
#define _BV(bit) (1 << (bit))
#endif

//controller library setup
Adafruit_MPR121 cap1 = Adafruit_MPR121();


// Keeps track of the last pins touched
// so we know when buttons are 'released'
uint16_t lasttouched = 0;
uint16_t currtouched = 0;

// Instantiate a CCPotentiometer object
CCPotentiometer potentiometer {
 A0,                                   // Analog pin connected to potentiometer
 {MIDI_CC::Channel_Volume, CHANNEL_1}, // Channel volume of channel 1
};

void setup() {

//sets root midi note out (middle C), values added for diffrent notes over 1 octave
 if (!cap1.begin(0x5A));

 Control_Surface.begin();
}

void loop()  {
//read when each sensor is touched
 currtouched  = cap1.touched();
 
// add number of each pin to root note for octave scale, read current and last touched for note on/off
// add 48 to bring up to middle C octave
 for (uint8_t i = 0; i < 12; i++) {
   if ((currtouched & _BV(i)) && !(lasttouched & _BV(i)) ) { 
       midi.sendNoteOn(i + 48, 127); 
       }
   if (!(currtouched & _BV(i)) && (lasttouched & _BV(i)) ) {
       midi.sendNoteOff(i + 48, 0);
       }
      
     }

 // reset state
 lasttouched = currtouched;

//control sureface needs its own loop command
 Control_Surface.loop();
}
```


https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/4c211d00-6aa9-41e1-ac68-faba1c7c16ae

![5f22766d210bf8c806ff83ed3e55d22](https://git.arts.ac.uk/24001444/PComp-Blog-2024/assets/1324/2d7fc6bf-2a10-42a8-aa71-a816fec55904)


---
