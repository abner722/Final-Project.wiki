int motorPin = 3;

int buzzerPin = 9;

int buttonPin=2;

int buttonState=0;

include "pitches.h"

// notes in the melody:

int melody[] = {NOTE_C4, NOTE_G3, NOTE_G3, NOTE_A3, NOTE_G3, 0, NOTE_B3, NOTE_C4};

// note durations: 4 = quarter note, 8 = eighth note, etc.:

int noteDurations[] = {4, 8, 8, 4, 4, 4, 4, 4};

void setup(){ 

  pinMode(motorPin, OUTPUT);

  pinMode(buzzerPin, OUTPUT);

  pinMode(buttonPin, INPUT);

  Serial.begin(9600);
  
} 
 
 
void loop(){ 

//read button state

  buttonState=digitalRead(buttonPin);

//checks to see if button is HIGH, does not play melody and spin motor if true

  if(buttonState==HIGH){

  digitalWrite(motorPin, 0);// sets motor speed to 0

  Serial.println("Button LOW"); //testing to see button state

  noTone(buzzerPin); // no signal sent to buzzer

  }

  else{

// buttonState is LOW plays melody and spins motor

    digitalWrite(motorPin, 175); //sets motor speed to 175

    Serial.println("Button HIGH");

    for (int thisNote = 0; thisNote < 8; thisNote++) {

    int noteDuration = 1000 / noteDurations[thisNote];

    tone(buzzerPin, melody[thisNote], noteDuration);

    // to distinguish the notes, set a minimum time between them.

    // the note's duration + 30% seems to work well:

    int pauseBetweenNotes = noteDuration * 1.30;

    delay(pauseBetweenNotes);
    
    }

  }
  
}