#DC Motor Source code:
int motorPin = 3;
 
void setup() 

{ 
  pinMode(motorPin, OUTPUT);

  Serial.begin(9600);

  while (! Serial);

  Serial.println("Speed 0 to 255");

} 
 
 
void loop() 

{ 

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