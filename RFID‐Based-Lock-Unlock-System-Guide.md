
## Introduction

This project aims to enhance arcade machine security by integrating an RFID system that allows players to lock and unlock the arcade screen using RFID cards. This document outlines the project, including theoretical foundations, hardware setup, software implementation, troubleshooting, and additional resources for future enhancements.

## Why add an RFID scanner to an arcade machine?

The client asked for a way to add tokens to games like you would add coins to a standard arcade machine. The ability to allow a game to be played if the token is valid is a system programmed at the game development level. However, the hardware element would be a coin slot mechanism or its modern alternative.

An RFID system allows the client to use student cards as an existing system of who can and cannot access the machine. The RFID unit can be tied to the system's password, meaning it can be locked or unlocked by a select few people, with the possibility for a future feature of an admin card being able to add tokens or plays to a game by swiping an authorized card.

### Intial Research on RFID 
**Library for RFID**: 

* https://randomnerdtutorials.com/security-access-using-mfrc522-rfid-reader-with-arduino/

* https://parafait.com/blog/rfid-solutions-for-fecs-arcades/

#### User Authentication and Access Control
* RFID for Players: Players can use RFID tokens as a means of identification and access control. Each player gets a unique RFID token that can be used to log into the arcade machine, allowing the system to track their scores, game progress, and credits.
* Personalized Experience: The system can use the information associated with the RFID token to load personalized settings, such as favorite games, difficulty levels, and custom avatars.

#### Payment and Credit Management
* Token as a Digital Wallet: RFID tokens can be linked to a digital wallet or account, enabling players to add credits or game tokens to their RFID token. This makes transactions cashless and more efficient.
* Pay-per-Play: Players can simply tap their RFID token on the reader to deduct credits and start a game, streamlining the payment process and reducing the need for physical coins or tokens.

#### Game Progress Tracking and Rewards
* Save Progress: For games that have progression or leveling systems, RFID tokens can be used to save the player's progress. Players can resume their game where they left off simply by scanning their token.
* Achievements and Rewards: The system can track achievements and reward players based on their performance and milestones achieved, which are recorded against their RFID token.

#### Multiplayer and Social Integration
* Multiplayer Sessions: RFID tokens can facilitate multiplayer setups where players can join a game by tapping their token, making it easy to track who is playing and their in-game actions.
* Social Features: Integration with social media or gaming networks can be facilitated through RFID, where players can share their achievements or compete with friends.

#### Maintenance and Analytics
* Usage Tracking: Arcade owners can use RFID data to track the popularity of games, peak usage times, and player engagement, helping in maintenance scheduling and business analysis.
* Inventory Management: RFID can help manage the inventory of physical assets in the arcade, such as headsets, controllers, and other equipment, by tracking their usage and location.
Implementation Considerations
* RFID Readers: Install RFID readers on each arcade machine to read the tokens.
* Software Integration: Develop or integrate software that can communicate with the RFID system to handle authentication, payments, progress tracking, and analytics.
* Security: Ensure that the RFID system is secure, protecting user data and preventing unauthorized access or fraud.
* User Interface: Design the arcade machines’ user interface to seamlessly integrate with RFID functionality, ensuring a user-friendly experience.


## Implementation Considerations
* RFID Readers: Install RFID readers on each arcade machine to read the tokens.
* Software Integration: Develop or integrate software that can communicate with the RFID system to handle authentication, payments, progress tracking, and analytics.
* Security: Ensure that the RFID system is secure, protecting user data and preventing unauthorized access or fraud.
* User Interface: Design the arcade machines’ user interface to seamlessly integrate with RFID functionality, ensuring a user-friendly experience.

### Theoretical Foundations and Technical Challenges
1. RFID Technology Overview:

* Principle: RFID (Radio-Frequency Identification) uses electromagnetic fields to automatically identify and track tags attached to objects. The tags contain electronically stored information which can be read from up to several meters away.
* Application in Access Control: In the context of PC security, RFID tags serve as authentication devices to grant or deny access, similar to traditional security badges but with the potential for more sophisticated digital integration.

2. Hardware Challenges:

* Arduino Uno Limitations: Initially, Arduino Uno was chosen for its accessibility and popularity. However, Uno's lack of USB-HID (Human Interface Device) support posed a significant challenge. USB-HID support is crucial for emulating keyboard inputs directly to a PC, which is a straightforward method to lock or unlock a machine.
* Switch to Arduino Pro Micro: The Arduino Pro Micro was selected for its native USB capabilities, allowing it to emulate a keyboard without additional hardware. This board supports the Keyboard.h library, enabling it to send keystrokes directly to the PC, crucial for inputting the lock/unlock commands.

### code at this stage
```
int push = 0;
int button = 7;
int ledr = 13;
int ledg = 12; 
const char code[8] = "unlock"; //string for computer password

void setup() {
  Serial.begin (9600); //begin watching serial 
  pinMode (button, INPUT);
  pinMode (ledr, OUTPUT);
  pinMode (ledg, OUTPUT);
}

void loop() {
  push = digitalRead(button); //constantly check to see if the button is pushed
  if (push == HIGH) { //if the button is pushed..
    Serial.write(code); //write the password...
    digitalWrite (ledr, LOW); //turn the red LED off and...
    digitalWrite (ledg, HIGH); //turn the green LED on and lastly,
    delay (250); //wait 250ms and restart.
  }
  else { //if the button is not pushed...
    digitalWrite (ledr, HIGH); //turn the red LED on,
    digitalWrite (ledg, LOW); //turn the green LED off,
    delay (100);
    digitalWrite (ledr, LOW); //blink the red LED until the button is pressed.
    delay (100);
  }
} 
```

3. Software Implementation Challenges:

* Device Firmware Upgrade (DFU) Mode: Encountering issues with DFU mode highlighted the complexities of modifying firmware. DFU mode is essential for reprogramming devices like the Arduino to perform tasks beyond their standard capabilities, such as emulating a keyboard.
* Driver and Library Issues: Technical hurdles such as missing drivers (AtLibUsbDfu.dll not found) and configuring the correct environment for Arduino sketches underscored the intricacies of device programming. https://docs.arduino.cc/retired/hacking/software/DFUProgramming8U2/

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/9ffc3ec2-472b-42aa-8974-61e75fac8ef3)


4. Integration and Security Implications:

* Windows Integration: Integrating with Windows operating systems involved navigating various security protocols that Windows enforces to prevent unauthorized access. This includes managing permissions and ensuring that simulated keyboard strokes do not trigger security alerts.
* Security Risks of Simulated Keystrokes: Using RFID to input a password via simulated keystrokes presents potential security risks, including vulnerability to intercepting the password. This necessitated a careful approach to ensure that the system remained secure against potential cyber threats.

### Full Code at this stage with Arduino Uno along with a python script

```
#include <SPI.h>
#include <MFRC522.h>

#define SS_PIN 10
#define RST_PIN 9
#define GREEN_LED_PIN 4  
#define RED_LED_PIN 5    
#define BUZZER_PIN 6     

MFRC522 mfrc522(SS_PIN, RST_PIN);
String rfidCard;

// Array of correct RFID card serial numbers
String correctCardSerials[] = {"99 232 44 247", "147 83 28 31"}; 
int numberOfCorrectCards = sizeof(correctCardSerials) / sizeof(correctCardSerials[0]);

enum State { LOCKED, UNLOCKED, DENIED };
State currentState = LOCKED;

unsigned long lastSwipeTime = 0;
const unsigned long timeoutDuration = 10000; // 10 seconds timeout

void setup() {
  Serial.begin(9600);
  Serial.println("Starting the RFID Reader...");
  SPI.begin();
  rfid.init();

  pinMode(GREEN_LED_PIN, OUTPUT);
  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT); // Initialize the buzzer pin as an output

  // Initial state setup
  updateState(LOCKED);
}

bool isCardAuthorized(String cardSerial) {
  for (int i = 0; i < numberOfCorrectCards; i++) {
    if (cardSerial == correctCardSerials[i]) {
      return true;
    }
  }
  return false;
}

void updateState(State newState) {
  currentState = newState;
  switch (currentState) {
    case LOCKED:
      digitalWrite(GREEN_LED_PIN, LOW);
      digitalWrite(RED_LED_PIN, HIGH);
      Serial.println("System is locked.");
      break;
    case UNLOCKED:
      digitalWrite(GREEN_LED_PIN, HIGH);
      digitalWrite(RED_LED_PIN, LOW);
      grantedBeep(); // Sound the buzzer for an authorized card
      Serial.println("Access granted."); // Print "Access granted" to the serial monitor
      break;
    case DENIED:
      digitalWrite(GREEN_LED_PIN, LOW);
      deniedBeep(); // Sound the buzzer for a denied card
      Serial.println("Access denied."); // Print "Access denied" to the serial monitor
      // Flash the red LED for DENIED state
      for (int i = 0; i < 5; i++) {
        digitalWrite(RED_LED_PIN, HIGH);
        delay(200);
        digitalWrite(RED_LED_PIN, LOW);
        delay(200);
      }
      updateState(LOCKED); // After flashing, go back to LOCKED state
      break;
  }
}

void loop() {
  unsigned long currentTime = millis();

  if (rfid.isCard()) {
    if (rfid.readCardSerial()) {
      rfidCard = String(rfid.serNum[0]) + " " + String(rfid.serNum[1]) + " " + String(rfid.serNum[2]) + " " + String(rfid.serNum[3]);
      Serial.println(rfidCard);

      if (isCardAuthorized(rfidCard)) {
        updateState(UNLOCKED);
        lastSwipeTime = currentTime;
      } else {
        updateState(DENIED);
      }
    }
    rfid.halt();
  } else {
    // Check for timeout to revert to LOCKED state
    if (currentState == UNLOCKED && currentTime - lastSwipeTime >= timeoutDuration) {
      updateState(LOCKED);
    }
  }
}

void grantedBeep() {
  // A quick double beep for 50 milliseconds each
  tone(BUZZER_PIN, 2000); // Set frequency to 2000 Hz
  delay(50);
  noTone(BUZZER_PIN);
  delay(50);
  tone(BUZZER_PIN, 2000);
  delay(50);
  noTone(BUZZER_PIN);
}

void deniedBeep() {
  // Beep for 200 milliseconds
  tone(BUZZER_PIN, 1000); // Set frequency to 1000 Hz
  delay(200);
  noTone(BUZZER_PIN); // Stop the tone
}
```

#### Description and Explanation of this code

1. RFID Scanning: Detects RFID tags and reads their serial numbers.
2. Access Control: Checks if the RFID tag is authorized and updates the system's state accordingly.
3. Feedback Mechanisms: Uses LEDs and a buzzer to provide visual and auditory feedback based on the access control result.
4. State Management: Manages the state of the system (locked, unlocked, denied) and reverts to a locked state after a timeout.

_This script effectively leverages the capabilities of the Arduino and MFRC522 RFID module to manage access control. This implementation showcases the practical application of RFID technology in security systems and the potential complexities involved in integrating hardware with specific software functions like direct system control_.

### Python Script
```
import serial
import time

# Set up the serial connection
ser = serial.Serial('COM3', 9600)  # Replace 'COM3' with your Arduino's COM port

def read_from_serial():
    while True:
        if ser.in_waiting > 0:
            line = ser.readline().decode('utf-8').rstrip()
            print(line)

def send_to_serial(command):
    ser.write(command.encode())

# Example of reading from the serial monitor
try:
    read_from_serial()
except KeyboardInterrupt:
    ser.close()
    print("Serial connection closed.")

# Example of sending a command to the Arduino
send_to_serial('YOUR_COMMAND_HERE')
```

#### Use cases

* Monitoring Serial Output: You can use this script to read and print data sent from the Arduino to the serial monitor. This is helpful for debugging and verifying that the Arduino is working as expected.
* Sending Commands: You can send commands from the Python script to the Arduino. This can be useful for testing how the Arduino responds to different inputs.

_### **Notes**

* Make sure you have the pyserial library installed. You can install it using pip install pyserial.
* Replace 'COM3' with the actual COM port your Arduino is connected to. You can find the COM port number in the Arduino IDE under Tools -> Port.
* This script runs in an infinite loop until you interrupt it (e.g., by pressing Ctrl+C).

### References used at this stage:

https://www.youtube.com/watch?v=reVaTPJBcaQ&list=WL&index=38

https://www.youtube.com/watch?v=Vd0F0XHzchY&t=107s

https://www.youtube.com/watch?v=FOpnDeJXLEA

### Decision-Making Process
1. Research and Community Engagement: Extensive research into existing technologies, combined with insights from community forums and existing documentation, guided the transition from Arduino Uno to Pro Micro. This shift was crucial for achieving the project goals within the technical limitations encountered.
2. Iterative Testing and Feedback: The project evolved through continuous testing and feedback, adjusting the approach as new information and challenges emerged. This iterative process was vital in refining the integration of RFID technology with PC security mechanisms.


## Experimentation with Arduino Leonardo Mini

As part of the ongoing exploration to enhance the RFID-based access control system, an attempt was made to integrate an Arduino Leonardo Mini. This variant was chosen for its USB capabilities, similar to the Arduino Leonardo but in a more compact form factor, which theoretically supports keyboard emulation out of the box.

#### Hardware Setup
* Components Used: Arduino Leonardo Mini, 10k ohm resistors, a buzzer, and LEDs.
* Configuration: The buzzer was connected with appropriate resistors to manage the current and voltage levels, ensuring it operated within safe parameters.

![Image (2)](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/71afbd66-c7bb-4598-b412-4e6576f2f62a)


![Image (1)](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/717a1c7a-a2ff-4c1b-950f-a058b73f5640)



### Observations and Challenges
1. Buzzer Functionality: The buzzer was successfully activated, indicating that the Arduino Leonardo Mini was capable of providing adequate power and handling basic output operations.
2. RFID Integration Issues: Despite the successful operation of the buzzer, the RFID functionality did not perform as expected. The RFID module did not activate or read the RFID tags when integrated with the Arduino Leonardo Mini.
3. LED Failures: Similar to the RFID, attempts to integrate LEDs into the system also failed, with the LEDs not lighting up as intended during the experiments.

### Analysis of Potential Issues and Troubleshooting Steps
1. Power Supply Issues:

* Insufficient Current: The Arduino Leonardo Mini, while compact, might struggle to provide sufficient current to power both the RFID module and other components simultaneously, especially if the power demands exceed the board’s output capacity.
* Voltage Regulation: Incorrect voltage application through resistors or direct connections might lead to insufficient voltage reaching the RFID module and LEDs.

2. Circuit Design:

* Wiring Errors: Incorrect or loose wiring connections could be a significant factor, especially in complex setups involving multiple components like LEDs, buzzers, and RFID modules.
* Resistor Values: Using inappropriate resistor values might lead to either excessive or inadequate current flow to the components, potentially causing non-operational behavior.

3. Component Compatibility:

* RFID Module Compatibility: Not all RFID modules are directly compatible with every type of Arduino board. Hardware compatibility issues could arise from differences in voltage levels or communication protocols.
* Pin Configuration: Mistakes in pin configuration, especially for boards with different layouts like the Leonardo Mini, can result in non-functional setups.

4. Soldering Quality:

* Cold Joints or Dry Joints: Poor soldering can lead to unreliable electrical connections, which might be intermittent or fail under minimal stress.
* Solder Bridges: Accidental solder bridges between closely spaced pins or pads could create shorts, preventing correct operation.

### Code at this stage 
```
#include <SPI.h>
#include <MFRC522.h>
 
#define SS_PIN 10
#define RST_PIN 9
#define MISO_PIN A1
#define MOSI_PIN 11
#define SCK_PIN 13
 
MFRC522 mfrc522(SS_PIN, RST_PIN);   // Create MFRC522 instance
 
void setup() {
  Serial.begin(9600);               // Initialize serial communications with the PC
  while (!Serial);                  // Wait for serial port to be available
  pinMode(MISO_PIN, INPUT);         // Manually set MISO pin as input
  pinMode(MOSI_PIN, OUTPUT);        // Manually set MOSI pin as output
  pinMode(SCK_PIN, OUTPUT);         // Manually set SCK pin as output
  SPI.begin();                      // Init SPI bus
  mfrc522.PCD_Init();               // Init MFRC522 card
  Serial.println("Scan an RFID card to see its UID...");
}
 
void loop() {
  // Look for new cards
  if (!mfrc522.PICC_IsNewCardPresent()) {
    return;
  }
 
  // Select one of the cards
  if (!mfrc522.PICC_ReadCardSerial()) {
    return;
  }
 
  // Print the UID of the card
  Serial.print("Card UID: ");
  for (byte i = 0; i < mfrc522.uid.size; i++) {
    Serial.print(mfrc522.uid.uidByte[i] < 0x10 ? " 0" : " ");
    Serial.print(mfrc522.uid.uidByte[i], HEX);
  }
  Serial.println();
 
  // Halt PICC
  mfrc522.PICC_HaltA();
}
```

## Current Feature and How It Works
### Hardware and Wiring Setup
* Arduino Pro Micro
* MFRC522 RFID Reader
* RFID Cards
* USB Cable (for programming and power)
* Connecting Wiresmming and power)
* Connecting Wires
* Breadboard 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/20488b13-5de1-4058-89c2-a076d7e0709e)

### The current hardware

![new](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/e7c0c6b1-60c7-4491-8ffa-9602e7a82295)

### Assembling the pins if disconnected 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/220c6279-404b-4a98-80dd-439f3e92cb70)

### Setup Instructions
1. Install Arduino IDE:
Download and install the Arduino IDE from Arduino's official website.

2. Install MFRC522 Library:
In the Arduino IDE, go to Sketch -> Include Library -> Manage Libraries.... Search for "MFRC522" and install the library.

3. Upload the Code:
Copy the provided code into the Arduino IDE. Connect your Arduino to your computer using a USB cable and upload the code.

4. Select the Board and make sure select the right port under tools in Arduino IDE 


#### Working:

* The setup function initializes the serial communication, keyboard, SPI, and the MFRC522 RFID reader.
* It also ensures the system starts in a locked state.

#### Reading RFID Cards:

* The loop function continuously checks for new RFID cards.
* When a card is detected, it reads the card's UID and stores it in the readid variable.

#### Validating Cards:

* The isCardValid function checks if the scanned card's UID matches any of the authorized UIDs stored in the cards array.

#### Locking and Unlocking the Screen:

* If the card is valid and the screen is currently unlocked, the lockScreen function is called to lock the screen.
* If the card is valid and the screen is currently locked, the unlockScreen function is called to unlock the screen by simulating keyboard inputs to enter the Windows password.

#### Changing the Windows Password:

* To change the Windows password, locate the unlockScreen function in the code.
* Replace "Cabinet24" with the new Windows password in the line Keyboard.print("Cabinet24");.

#### Reading and Adding Card UIDs:

* To read the UID of a new RFID card, open the Arduino IDE's Serial Monitor (set the baud rate to 9600).
* Scan the new card with the RFID reader.
* The Serial Monitor will display the card's UID.
* Copy this UID and add it to the cards array in the code. For example: 
```
const String cards[] = {
  "3A3D9D9E",
  "3AF3BE9E",
  "E222CF1D",
  "NEW_CARD_UID"  // Add the new UID here
};
```

#### Storing Multiple Cards:

* To store multiple cards, simply add the UIDs of the authorized cards to the cards array as shown above.
* Ensure each UID is unique and properly formatted.

### Troubleshooting if needed 
#### Possible Issues and Solutions

#### RFID Reader Not Detected:

* Issue: The RFID reader is not detected or does not read any cards.

* Solution:
1. Check all connections between the RFID reader and the Arduino.
2. Ensure the RFID reader is powered (use the 3.3V pin, not the 5V pin).
3. Verify the wiring according to the wiring diagram provided.

#### Incorrect UID Read:

* Issue: The RFID reader is not detected or does not read any cards.

* Solution:
1. Check all connections between the RFID reader and the Arduino.
2.Ensure the RFID reader is powered (use the 3.3V pin, not the 5V pin).
3. Verify the wiring according to the wiring diagram provided.

#### Screen Not Locking/Unlocking:

* Issue: The screen does not lock or unlock when a card is presented.

* Solution:
1. Verify the card UID is correctly added to the cards array.
2. Check the Serial Monitor for any error messages.
3. Ensure the keyboard inputs are correctly simulated by the Arduino.

#### Serial Monitor Not Showing Data:

* Issue: No data is displayed on the Serial Monitor.

* Solution:
1. Ensure the baud rate is set to 9600 in the Serial Monitor.
2. Check the Arduino code for any missing Serial.begin(9600); in the setup function.

#### Issues with Keyboard Library:

* Issue: The Arduino may not be recognized as a keyboard.

* Solution:
1. Ensure you are using an Arduino that supports the Keyboard library (e.g., Arduino Pro Micro).
2. Verify the Keyboard library is correctly included in the code.

### Bug Encountered During Testing at this stage

### Bug Description
While testing the RFID system with the actual Arduino setup, a bug was encountered where the screen was not locking with an unrecognized card. Additionally, when the screen was locked with a recognized card, it stored the state and unlocked the screen by itself after a few seconds.

### Possible Reason
The bug was likely caused by improper state management and handling of recognized and unrecognized cards. The system failed to maintain the correct locked state when an unrecognized card was presented and incorrectly transitioned to the unlocked state after a delay.

### Fix
To address the bug, the state management logic was refined to ensure the system correctly locks and unlocks the screen based on recognized cards. The following changes were made:

Proper State Check:

Added checks to ensure the system correctly transitions between locked and unlocked states based on the presence of recognized cards.

Clear Delay:

Removed any unintended delays that caused the system to unlock by itself.


### Disabling the Lock Screen

#### Before 

![windows10-lock-screen-590x332 (1)](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/94348b6c-e16d-4bb5-873a-a5a7948aab5e)

#### After

![Image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/c3d50ed0-fedc-4c83-b09c-237e762afca7)


In order to make the password work seamlessly, the lock screen needs to be disabled using the registry. Follow these steps:

1. Press Win + R, type regedit, and press Enter to open the Registry Editor.
2. Needed to create the path if does not exist: 

``` HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization ```

3. If the Personalization key does not exist, create it by right-clicking on Windows, selecting New -> Key, and naming it Personalization.
4. Within the Personalization key, create a new DWORD (32-bit) Value named NoLockScreen.
5. Double-click on NoLockScreen and set its value to 1.
6. Close the Registry Editor and restart your computer.

* For detailed instructions, refer to this: https://petri.com/disable-windows-10-lock-screen/


_Next Steps: Future enhancements could include exploring more secure communication protocols between the RFID reader and the PC, possibly integrating more advanced cryptographic techniques to safeguard the data transmission_.

### Reflection and Learning
Throughout the project, challenges such as hardware limitations of the Arduino Uno and the complexities of system integration with Windows emphasized the importance of selecting appropriate tools and understanding the target system’s security mechanisms. The shift to Arduino Pro Micro highlighted a key aspect of engineering projects: the need for flexibility and adaptability in the face of unforeseen technical challenges.

## Further Reading and References:
For those looking to further explore RFID technology and Arduino-based projects, here are some useful resources:

https://www.arduino.cc/

https://www.rfidjournal.com/

https://www.rfidjournal.com/


### Future Developments 

#### Compact Case Design for RFID System Integration  ``` https://www.thingiverse.com/thing:5453486```

* Overview
The images provided showcase a compact case designed specifically for an RFID module, which plays a crucial role in your RFID-based access control system for a Windows PC. The design appears to be custom-made, likely using 3D printing technology, to house an RFID module efficiently while ensuring that the device remains portable, protected, and easy to integrate into various environments.

* Design Features and Functional Benefits

Custom Fit: The case is tailored to snugly fit the dimensions of the RFID module, which helps protect the electronic components from physical damage, dust, and static interference that could affect its functionality.

Accessibility: Openings in the case suggest that it allows easy access to the RFID module's ports and connectors, ensuring that cables can be connected and disconnected without removing the module from the case.

Mounting Points: The corners of the case include holes for screws or bolts, which offer options for securely mounting the case to a surface. This feature is particularly useful in setups where stability is crucial, such as entry control systems at doors or gates.

Material: The use of what appears to be a durable plastic or resin indicates that the case is lightweight yet sturdy enough to withstand regular use without adding significant bulk or weight to the device.

Aesthetic and Professional Appearance: The clean and professional design not only provides practical benefits but also enhances the aesthetic appeal of the technology, making it more suitable for visible installation in professional or public environments.

#### Integration with Limited Hardware

Ease of Deployment: Smaller, well-designed cases allow for easier deployment in diverse settings without the need for extensive modifications to existing infrastructure.

Reduced Material Use: Compact designs require less material, which can reduce costs and make the case more environmentally friendly.

Enhanced Portability: A smaller, lightweight case enhances the portability of the RFID system, allowing it to be easily moved or repositioned as needed without requiring significant effort or disruption.

![large_display_WhatsApp_Image_2022-08-08_at_14 58 23](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/7aab5317-10cb-4583-9f83-426fcff39fe6)

#### Next steps would be to implement adding cards automatically without having to hard code and to hash the computer password.