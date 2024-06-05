### Introduction

This document provides a step-by-step guide to understanding, setting up, and using the RFID-based lock/unlock system integrated with an Arduino. The system uses RFID cards to lock and unlock a screen by simulating keyboard inputs.


### Wiring Diagram

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/20488b13-5de1-4058-89c2-a076d7e0709e)


### Setup Instructions
1. Install Arduino IDE:
Download and install the Arduino IDE from Arduino's official website.

2. Install MFRC522 Library:
In the Arduino IDE, go to Sketch -> Include Library -> Manage Libraries.... Search for "MFRC522" and install the library.

3. Upload the Code:
Copy the provided code into the Arduino IDE. Connect your Arduino to your computer using a USB cable and upload the code.

4. Select the Board and make sure select the right port under tools in Arduino IDE 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/64877434/b7463488-6c7d-4de2-b12f-99f0c9bfab07)


### How It Works
1. Setup:

* The setup function initializes the serial communication, keyboard, SPI, and the MFRC522 RFID reader.
* It also ensures the system starts in a locked state.

2. Reading RFID Cards:

* The loop function continuously checks for new RFID cards.
* When a card is detected, it reads the card's UID and stores it in the readid variable.

3. Validating Cards:

* The isCardValid function checks if the scanned card's UID matches any of the authorized UIDs stored in the cards array.

4. Locking and Unlocking the Screen:

* If the card is valid and the screen is currently unlocked, the lockScreen function is called to lock the screen.
* If the card is valid and the screen is currently locked, the unlockScreen function is called to unlock the screen by simulating keyboard inputs to enter the Windows password.

5. Changing the Windows Password:

* To change the Windows password, locate the unlockScreen function in the code.
* Replace "Cabinet24" with the new Windows password in the line Keyboard.print("Cabinet24");.

6. Reading and Adding Card UIDs:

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

7. Storing Multiple Cards:

* To store multiple cards, simply add the UIDs of the authorized cards to the cards array as shown above.
* Ensure each UID is unique and properly formatted.

### Troubleshooting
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


### Disabling the Lock Screen
In order to make the password work seamlessly, the lock screen needs to be disabled using the registry. Follow these steps:

1. Press Win + R, type regedit, and press Enter to open the Registry Editor.
2. Needed to create the path if does not exist: 

``` HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization ```

3. If the Personalization key does not exist, create it by right-clicking on Windows, selecting New -> Key, and naming it Personalization.
4. Within the Personalization key, create a new DWORD (32-bit) Value named NoLockScreen.
5. Double-click on NoLockScreen and set its value to 1.
6. Close the Registry Editor and restart your computer.

* For detailed instructions, refer to this: https://petri.com/disable-windows-10-lock-screen/







