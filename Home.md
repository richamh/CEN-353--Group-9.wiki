![](https://outlook.office.com/owa/service.svc/s/GetAttachmentThumbnail?id=AAMkAGFiMDUyOTYzLWY5OTgtNDExZi1hMWFhLTEyZTI1ZTFkOGIzOQBGAAAAAAD1h87F3xbYS69CZy0FBDSJBwD0STt4s7xdQZAk%2B4hZ9kVOAAAAAAEMAAD0STt4s7xdQZAk%2B4hZ9kVOAAJhLSdCAAABEgAQAEfA06fLjINNt%2F1ZYfokwXg%3D&thumbnailType=2&X-OWA-CANARY=HKHKpaKzFE-EJcljcudTr0CCCDVkPNUYM98wgPM-M1Xht_wDNxUNKCpzFzXrGUP5Ka1QUVmvfkg.)![](https://mail.google.com/mail/u/0/?ui=2&ik=c699f1cad1&view=fimg&th=1602a200778f1fbc&attid=0.2&disp=emb&attbid=ANGjdJ-LiX-10jNS-5d8MRFynG5-ICjxcqvWqw3UKe7kPZ3vUEylhhPzmz2yvP1Jf7T9hTuQw7iBRzDsDUlU7XUNyUqehzTLUig-S5voH0Ljo8DX3RoRR3L-LyaUvdA&sz=s0-l75-ft&ats=1512535241484&rm=1602a200778f1fbc&zw&atsh=1)![](https://mail.google.com/mail/u/0/?ui=2&ik=c699f1cad1&view=fimg&th=1602a200778f1fbc&attid=0.1&disp=emb&attbid=ANGjdJ9UTSmp9dKZfFEjcFy6uoI6juIwfwBZzM7yJrsySnJn3d23hQOQ0iab9nMrMcv2cZ5p4wwam134XRVf6l6WmUr05-HX4ZoMlC6Vuseci1BHtgTBI8P09rjoXh4&sz=s0-l75-ft&ats=1512535241484&rm=1602a200778f1fbc&zw&atsh=1)\|-SCHEMATIC file:///Users/michaelamoah/Downloads/Screenshot%20(13)%20(3).png

-PARTS LIST: 
3 LED, 6  Resistors( 3 (330) resistors and 3 (1k) resistors),1 Arduino Uno ,1  Bread Board ,20 wires connected,1 Buzzer,1 USB,  3 Buttons

-Introduction: 
The point of this project was to test our skills using an Arduino uno and coding. The Arduino uno is a micro-controller board that has different ports on it called “pins”. These pins are can be connected using the wires and resistors that are available with the Arduino uno kit to create simple computers. The Arduino has a USB port so the user can power and download Code onto it and run different programs. The point of this project was to create a Simon says game using the Arduino kit and C++, to present it, and to describe it in detail how it is done. There were multiple tools in our disposal to help us create the schematic and the program. TinkerCAD was a online program that was able to help us wire an Arduino uno board and run the code on it without actually touching a kit. This program gave us the schematic and helped us test code before running it on an actual Arduino.  

-Summary:

Using TinkerCAD as a guide saw that we needed 3 LED, 3 buttons, 6 Resistors( 3 (330) resistors and 3 (1k) resistors), Arduino Uno , Bread Board ,20 wires ,1 Buzzer, and 1 USB. Once we had the schematic up on our TinkerCAD program, we began to construct the Simon Says game with the use of the Arduino uno and the breadboard. With the use of the wires the LEDs, buttons, and resistors were all able to be connected to both the breadboard and Arduino Uno. The yellow LED was connected by grounding one end and connecting the other end to a 300 ohm resistor, who had the other end connected to pin 13 on the bread board. The green LED also had one grounded end while the other end connected another 300 ohm resistor, who's other end was also grounded. Lastly, the blue LED was also grounded one end while the other end to the last 300 ohm resistor, which had the other end also grounded.
The next thing that followed was to connect the buttons to the LEDs. Using 3 (1k) resistors, one end is connected to the power on Arduino (5 volt pin) while the other end is connected to one of the four corners of the yellow LED button. Using the same corner the button is then connected to pin 2 and another corner on the button is then grounded. The same follows for the green LED, with the exception that one corner of the button is connected to pin 4. Last for the blue LED, same thing as previous two LEDs, except that one of the corners of the button is connected to pin 7. Once all the buttons and LEDs are connected, the only thing left is to connect the Buzzer to pin 9 on one end and ground the other end on the Arduino. Once everything is put together, we wrote up a code that shows commands for when the LED should light up and specific patterns we want it to play, and a way to notify the user when they get the pattern wrong via LEDs flashing or sound. The last thing to do is to then upload the code that will cause the Arduino play different patterns as part of the game. Downloading the Arduino app and using the USB to connect the Arduino uno to the app, we can then run the code and play the game.

-Conclusion: 

Parts from an Arduino Uno Kit was connected to a breadboard in order to create a working "Simon says"  game that would be programmed by an Arduino code which included all the parts in the kit. Additionally, the  code would be where we made adjustments  to the delays, buzzer sounds, brightness of the lights, etc. Lastly, the program is supposed to run with a constant pattern based off of the users input and if its correct the game continue to increase its difficulty but if an error is made then a specific sound is made and it resets.

ARDUINO CODE:

const int buttonPinYellow = 2;  //Yellow button to pin 2
const int buttonPinGreen = 4; //Green button to pin 4
const int buttonPinBlue = 7; //Blue button to pin 7

const int ledPinYellow =  13; //Yellow LED to pin 13      
const int ledPinGreen = 12;  //Green LED to pin 12
const int ledPinBlue =8;  //Blue LED to pin 8

int buttonStateYellow = 0; //Saves yellow button state  
int buttonStateGreen = 0; //Saves green button state
int buttonStateBlue = 0; //Saves blue button state



const int buzzer = 9;  //Buzzer to pin 9
int colors[20]; //Array to keep track of colors

int randNumber;   //Random number variable
bool needGenerator = true;     //Controls color generator loop
bool play = false;          //Controls when the game is played
int lightNumber = 0;     //Color counter
int level = 1;     //Number of colors for each level
bool fail = false;   //Controls Playing loop
bool sound = false;   //Controls Sound loop
int notes[13] = {261, 247, 233, 220, 207, 196, 185, 175, 164, 155, 147, 139, 130}; //Note frequencies  from C4 - C3

void setup() 
{
  pinMode(ledPinYellow, OUTPUT); //sets yellow LED as output
  pinMode(ledPinGreen, OUTPUT);  //sets green LED as output
  pinMode(ledPinBlue, OUTPUT);  //sets blue LED as output
  
  pinMode(buttonPinYellow, INPUT); //sets yellow button as input
  pinMode(buttonPinGreen, INPUT); //sets green button as input
  pinMode(buttonPinBlue, INPUT); //sets blue button as input
  
  
  pinMode(buzzer, OUTPUT);   //sets buzzer as output
}

void loop() 
{
  if (needGenerator == true)      //Start color generator loop
  {
    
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
    
  }              //End generator Loop
    if (fail == false && play == true) //Playing Loop
    {
      
      buttonStateYellow = digitalRead(buttonPinYellow); //Reads yellow button
      buttonStateGreen = digitalRead(buttonPinGreen);  //Reades green button
      buttonStateBlue = digitalRead(buttonPinBlue);   //Reades blue button
       

  if (buttonStateYellow == LOW) 
   {  
      digitalWrite(ledPinYellow, HIGH); //Turns on yellow LED
      tone(buzzer,261);     //Sends middle C sound signal
      delay(500);       //Delays half a second
      noTone(buzzer);      //Turns off tone
      digitalWrite(ledPinYellow, LOW);
      if (colors[lightNumber] != 1)
      {
        sound = true;      //turns on Sound Loop
        fail = true;      //Checks to see if correct
      }
      lightNumber++;        //Increases counter                  
   }  
  if (buttonStateGreen == LOW)
    {
       digitalWrite(ledPinGreen, HIGH); //Turns on green LED
       tone(buzzer, 329);     //Sends one octave above middle C sound signal
       delay(500);       //Delays half a second
       noTone(buzzer);      //Turns off tone
       digitalWrite(ledPinGreen, LOW);
       if (colors[lightNumber] !=  2)
        {
          sound = true;      //Turns on sound Loop
          fail = true;      //Checks to see if correct color
        }
       lightNumber++;        //Increases counter
    } 
  if (buttonStateBlue == LOW) 
    {
       digitalWrite(ledPinBlue, HIGH);  //Turns on blue LED
       tone(buzzer, 392);     //Sends two octaves above middle C sound signal
       delay(500);       //Delays half a second
       noTone(buzzer);      //Turns off tone
       digitalWrite(ledPinBlue, LOW);
       if (colors[lightNumber] != 3)
        {
          sound = true;      //Turns on Sound loop
          fail = true;      //Checks to see if correct color
        }
       lightNumber++;        //Increasese counter
  }
  if (lightNumber == level)
   {
      needGenerator = true;
      play = false;
      level++;
      lightNumber = 0;
      delay(1000);
    }
  }      //End Playing Loop
    
    
    
if (sound == true)  //Start Sound Loop
 {
   delay(500);      //Delays half a second
   int flash = 0;     //Flash counter
   while (flash < 3)
     {
        digitalWrite(ledPinYellow, HIGH); //Turn lights on
        digitalWrite(ledPinGreen, HIGH);
        digitalWrite(ledPinBlue, HIGH);
        delay(250);       //Delay .25 seconds
        digitalWrite(ledPinYellow, LOW); //Turns light off
        digitalWrite(ledPinGreen, LOW);
        digitalWrite(ledPinBlue, LOW);
        delay(100);
        flash++;       //Increases flash counter
      }
   int soundCount = 0;     //Sound counter
   while(soundCount < 13)
    {
       tone(buzzer, notes[soundCount]); //Plays note
       delay(83);       //Delays 1/12 second
       soundCount++;      //Increases count
    }
   delay(917);       //Delays one second
   noTone(buzzer);      //Turns off sound      
   sound = false;     //Turns off Sound loop             
}     //End Sound Loop
}  //End Loop()void setup()




The pictures above should be right clicked to open 