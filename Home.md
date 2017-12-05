3 LED, 6  Resistors( 3 (330) resistors and 3 (1k) resistors),1 Arduino Uno ,1  Bread Board ,20 wires connected,1 Buzzer,1 USB



Conclusion: Parts from an Aduino Uno Kit was connected to a breadboard in order to create a working simon says  game that would be programmed by an arduino code which included all the parts in the kit. Additionally, the  code would be where we made adjustments  to the delays, buzzer sounds, brightness of the lights, 

const int resetPin = 3; const int buttonPinYellow = 2; //Yellow button to pin 2 const int buttonPinGreen = 4; //Green button to pin 4 const int buttonPinBlue = 7; //Blue button to pin 7

const int ledPinYellow = 13; //Yellow LED to pin 13
const int ledPinGreen = 12; //Green LED to pin 12 const int ledPinBlue =8; //Blue LED to pin 8

int buttonStateYellow = 0; //Saves yellow button state
int buttonStateGreen = 0; //Saves green button state int buttonStateBlue = 0; //Saves blue button state int resetState = 0;

const int buzzer = 9; //Buzzer to pin 9 int colors[20]; //Array to keep track of colors

int randNumber; //Random number variable bool needGenerator = true; //Controls color generator loop bool play = false; //Controls when the game is played int lightNumber = 0; //Color counter int level = 1; //Number of colors for each level bool fail = false; //Controls Playing loop bool sound = false; //Controls Sound loop int notes[13] = {261, 247, 233, 220, 207, 196, 185, 175, 164, 155, 147, 139, 130}; //Note frequencies from C4 - C3

void setup() { pinMode(ledPinYellow, OUTPUT); //sets yellow LED as output pinMode(ledPinGreen, OUTPUT); //sets green LED as output pinMode(ledPinBlue, OUTPUT); //sets blue LED as output

pinMode(buttonPinYellow, INPUT); //sets yellow button as input pinMode(buttonPinGreen, INPUT); //sets green button as input pinMode(buttonPinBlue, INPUT); //sets blue button as input pinMode(resetPin, INPUT);

pinMode(buzzer, OUTPUT); //sets buzzer as output }

void loop() { if (needGenerator == true) //Start color generator loop {

if (lightNumber < level)
{ 
 while (lightNumber < level )
 {
 if (lightNumber == (level - 1) )
  {
    randNumber = random(1,4);    //Picks random number
    colors[lightNumber] = randNumber;    //Stores randomly picked color
   
  }
  if (colors[lightNumber] == 1)
  {
    digitalWrite(ledPinYellow, HIGH);  //Sets Yellow LED high
    tone(buzzer, 261);      //Plays C4
    delay(1000);       //Delays one second
    digitalWrite(ledPinYellow, LOW);  //Turns off LED
    noTone(buzzer);       //Turns off buzzer
  }
  
  if(colors[lightNumber] == 2)
  {
    digitalWrite(ledPinGreen, HIGH);  //Sets green LED high
    tone(buzzer, 329);      //Plays E4
    delay(1000);       //Delays one second
    digitalWrite(ledPinGreen, LOW);   //Turns off LED
    noTone(buzzer);       //Turns off buzzer
  }
  
  if(colors[lightNumber] == 3)
  {
    digitalWrite(ledPinBlue, HIGH);   //Sets green LED high
    tone(buzzer, 392);      //Plays G4
    delay(1000);       //Delays one second
    digitalWrite(ledPinBlue, LOW);   //Turns off LED
    noTone(buzzer);       //Turns off buzzer
  }
  delay(500);            //Delays one second
  lightNumber++;         //Increases counter
 }                    //End while loop
}                    //End color generator loop
needGenerator = false;       //prevents loop from being repeated
play = true;
lightNumber = 0;       //Resets lightNumber
} //End generator Loop if (fail == false && play == true) //Playing Loop {

  buttonStateYellow = digitalRead(buttonPinYellow); //Reads yellow button
  buttonStateGreen = digitalRead(buttonPinGreen);  //Reads green button
  buttonStateBlue = digitalRead(buttonPinBlue);   //Reads blue button
if (buttonStateYellow == LOW) {
digitalWrite(ledPinYellow, HIGH); //Turns on yellow LED tone(buzzer,261); //Sends middle C sound signal delay(500); //Delays half a second noTone(buzzer); //Turns off tone digitalWrite(ledPinYellow, LOW); if (colors[lightNumber] != 1) { sound = true; //turns on Sound Loop fail = true; //Checks to see if correct } lightNumber++; //Increases counter
}
if (buttonStateGreen == LOW) { digitalWrite(ledPinGreen, HIGH); //Turns on green LED tone(buzzer, 329); //Sends one octave above middle C sound signal delay(500); //Delays half a second noTone(buzzer); //Turns off tone digitalWrite(ledPinGreen, LOW); if (colors[lightNumber] != 2) { sound = true; //Turns on sound Loop fail = true; //Checks to see if correct color } lightNumber++; //Increases counter } if (buttonStateBlue == LOW) { digitalWrite(ledPinBlue, HIGH); //Turns on blue LED tone(buzzer, 392); //Sends two octaves above middle C sound signal delay(500); //Delays half a second noTone(buzzer); //Turns off tone digitalWrite(ledPinBlue, LOW); if (colors[lightNumber] != 3) { sound = true; //Turns on Sound loop fail = true; //Checks to see if correct color } lightNumber++; //Increases counter } if (lightNumber == level) { needGenerator = true; play = false; level++; lightNumber = 0; delay(1000); } } //End Playing Loop

if (sound == true)  //Start Sound Loop
{ delay(500); //Delays half a second int flash = 0; //Flash counter while (flash < 3) { digitalWrite(ledPinYellow, HIGH); //Turn lights on digitalWrite(ledPinGreen, HIGH); digitalWrite(ledPinBlue, HIGH); delay(250); //Delay .25 seconds digitalWrite(ledPinYellow, LOW); //Turns light off digitalWrite(ledPinGreen, LOW); digitalWrite(ledPinBlue, LOW); delay(100); flash++; //Increases flash counter } int soundCount = 0; //Sound counter while(soundCount < 13) { tone(buzzer, notes[soundCount]); //Plays note delay(83); //Delays 1/12 second soundCount++; //Increases count } delay(917); //Delays one second noTone(buzzer); //Turns off sound
sound = false; //Turns off Sound loop
} //End Sound Loop resetState = digitalRead(resetPin); if (resetState == LOW) { needGenerator = true; //Controls color generator loop play = false; //Controls when the game is played lightNumber = 0; //Color counter level = 1; //Number of colors for each level fail = false; //Controls Playing loop sound = false; //Controls Sound loop } } //End Loop()

