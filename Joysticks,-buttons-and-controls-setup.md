# Hardware used

Buttons: Six aside with two start/escape buttons (8 each) [Red](https://www.jaycar.co.nz/red-arcade-button-switch-with-led-illumination/p/SP0662) and [Green](https://www.jaycar.co.nz/green-arcade-button-switch-with-led-illumination/p/SP0665)

USB interfaces: [USB Interface](https://www.jaycar.co.nz/usb-interface-for-joystick-and-buttons/p/XC9046)

Joysticks: [Two of these](https://www.jaycar.co.nz/arcade-joystick-with-microswitches/p/SM1052)

# Software used
To map the joystick and buttons to keyboard buttons or a mouse, [AntiMicroX](https://github.com/AntiMicroX/antimicrox#) - [Download](https://github.com/AntiMicroX/antimicrox/releases)
AntiMicroX works on the following systems:
* Windows
* Flatpak
* AppImage
* Debian/Ubuntu
* Fedora
* Arch Linux distros
* OpenSUSE

It is open-source and free, so it is a very interesting tool to use with some strange challenges encountered along the way. 

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/0ed4b623-7d7e-4765-b5c8-9ad7d631759d)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/4376a7ed-4206-4b23-8983-91c212f2f496)

## Relevant issues and pull requests

These issues talked about how we decided on the configuration:\
Keyboard control layout: [Test keyboard controls #68](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/68)\
Mouse control layout: [Testing mouse controls #62](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/62)\
Communication with game devs: [Talk to the game devs about controls used #61](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/61)

These were finding ways to load profiles into AntiMicroX:\
Loading profiles via script: [ Find a way to load a profile on Anti Micro X #67 ](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/67)\
Anti Micro script launches when a game launches: [ Get antimicro script running before game execution #111 ](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/111)\
Load a profile based on .txt file reading: [ 78 load profile from txt #85 ](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/pull/85)\
Pull request for profile loading: [ 67 load profile on anti micro x #71 ](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/pull/71)

# Configuration
![329136500-e699fc09-145b-4917-9e02-79a09d38ae60](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/37f53c66-5587-4679-a195-bd02ee8f90b0)
![329137422-3946d298-1b3f-4fda-bc91-bf3920c87bbb](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/a6b4e4f7-4a74-4306-a660-993a8bd70fce)
![328068129-4bd24d91-3da9-4076-8a9a-cb3868f018b3](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/07a71a47-baa7-4b86-9e17-c90bbadbd133)

# How profiles are loaded

```
import subprocess
import time
import glob

# Define paths for profiles and AntiMicroX
antimicrox_path = r"C:\Program Files\AntiMicroX\bin\antimicrox.exe"
mouse_profile_path = r"mouse.gamecontroller.amgp"
keyboard1_profile_path = r"keyboard1.gamecontroller.amgp"
keyboard2_profile_path = r"keyboard2.gamecontroller.amgp"

#Load profile based on input
def load_profile(input_device):
    if input_device.lower() == "mouse":
        mouseCommand = [antimicrox_path, "--hidden", "--profile", mouse_profile_path]
        try:        
            subprocess.run(mouseCommand, check=True)
        except Exception as e:
            print(f"Error executing command: {e}")
    elif input_device.lower() == "keyboard":
        # Load keyboard1 profile onto joystick 1 and keyboard2 profile onto joystick 2
        command = [antimicrox_path, "--unload", "1", "--hidden"]
        command1 = [antimicrox_path, "--profile-controller", "1", "--profile", keyboard1_profile_path]
        command2 = [antimicrox_path, "--unload", "2"]
        command3 = [antimicrox_path, "--profile-controller", "2", "--profile", keyboard2_profile_path]
        try:        
            subprocess.Popen(command)
            time.sleep(3)
            subprocess.Popen(command1)
            time.sleep(3)
            subprocess.Popen(command2)            
            # Terminate the first instance of AntiMicroX in order to load correctly
            kill_antimicrox()
            time.sleep(3)
            subprocess.Popen(command3)
        except Exception as e:
            print(f"Error executing command: {e}")
    else:
        print("Invalid input device. Please choose 'Mouse' or 'Keyboard'.")
        return

# Command to kill AntiMicroX process
def kill_antimicrox():
    subprocess.run(["taskkill", "/f", "/im", "antimicrox.exe"])

# Commands to find the line in path with Control:
def find_control_line(file_path):
    try:
        with open(file_path, 'r') as file:
            for line in file:
                if line.startswith("Controller:"):
                    return line.strip().split(":")[1].strip()
        print("Controller line not found in the file.")
        return None
    except FileNotFoundError:
        print(f"Error: File '{file_path}' not found.")
        return None

# Path to the file containing input device
text_files = glob.glob("*.txt")
# Find the control line in a text file

if not text_files:
    print("No text files found in the directory.")
else:
    for file_path in text_files:
        input_device = find_control_line(file_path)
        if input_device:
            load_profile(input_device)
``` 

## Issues found

AntiMicroX is a very cool, open source piece of software to use but it is extremely unreliable to use consistently. It often reloads profiles whenever it feels like it and writing scripts for it included very weird workarounds such as killing it to clear and reload the second profile.

A lot of the screws come loose so they will need a more permanent fixture. This includes the buttons plastic ones and the nuts under the joysticks. 

The buttons have an issue with the magnets getting stuck down and "jamming" repeatedly pressing it can fix this issue but it may be necessary to de-magnetise the lower connection with some heat, possibly a soldering iron. Remembering to be careful to not damage the components or melt the plastic. 
Relevant [video](https://private-user-images.githubusercontent.com/104808327/335009256-e4d91e69-a109-47eb-9740-974ba6a44cec.mp4?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTc2NDYyODAsIm5iZiI6MTcxNzY0NTk4MCwicGF0aCI6Ii8xMDQ4MDgzMjcvMzM1MDA5MjU2LWU0ZDkxZTY5LWExMDktNDdlYi05NzQwLTk3NGJhNmE0NGNlYy5tcDQ_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwNjA2JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDYwNlQwMzUzMDBaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT01ODE1ZTM4MjA2MzgwNGM4ZGE0OTE5YjQ3NTBmOWMyOTU1NzFkMWNlODg4ZjAwMjVlODAwZTczZjI1YWRkZDUyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.mbOcI8BTPOO4qjHGGTDe-3saUOUjS8uYZQRuo6fEVbg)
[Issue](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/110)

## Future ideas

It may be a good idea to look into how to have the controls inputting directly as joystick inputs. That means there is no need for loading profiles at all, future game devs will have to manually configure joystick inputs. 

Another possibility is combining the joystick inputs to one USB so only one profile needs to be loaded on AntiMicroX across the entire board. 
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/81aa8616-6e39-4f7d-bff9-c03c68b7ccdb)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/1d946f2f-6418-4371-bdd7-0d54f33198e1)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/f8e616dc-961d-4da1-b124-e0d5e5741462)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/3f723611-9c94-47a8-9ebc-cbc0bb90d60c)



