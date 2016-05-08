# Tone Source Code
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

    // to calculate the note duration, take one second

    // divided by the note type.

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

source: Arduino example code, pitches.h is also included in the library

#DC Motor Source code:
    int motorPin = 3;
 
    void setup() 

    { 
    pinMode(motorPin, OUTPUT);

    Serial.begin(9600);

    while (! Serial);

    Serial.println("Speed 0 to 255");

    } 
 
 
    void loop(){ 
    if (Serial.available())
    {
    int speed = Serial.parseInt(); 

    if (speed >= 0 && speed <= 255) // This if statement will prevent the user from entering invalid motor speeds 
  
    {
      analogWrite(motorPin, speed); 
    }

    }

    }
 
source:https://github.com/Make-Magazine/UMP-Sample-Code/blob/master/_5V_Motor_Control/_5V_Motor_Control.ino
accessed 4/20/16
