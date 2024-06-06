# Hardware used

Buttons: Six aside with two start/escape buttons (8 each) [Red](https://www.jaycar.co.nz/red-arcade-button-switch-with-led-illumination/p/SP0662) and [Green](https://www.jaycar.co.nz/green-arcade-button-switch-with-led-illumination/p/SP0665)

USB interfaces: [USB Interface](https://www.jaycar.co.nz/usb-interface-for-joystick-and-buttons/p/XC9046)

Joysticks: [Two of these](https://www.jaycar.co.nz/arcade-joystick-with-microswitches/p/SM1052)

# Software used
When connecting the Joystick button panel, they will appear as joystick's when connected to a PC.\
To map the joystick and buttons to keyboard buttons or a mouse, [AntiMicroX](https://github.com/AntiMicroX/antimicrox#) [Download](https://github.com/AntiMicroX/antimicrox/releases)

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/4483969/0ed4b623-7d7e-4765-b5c8-9ad7d631759d)

## Relevant issues and pull requests

These issues talked about how we decided on the configuration:\
https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/68

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/62

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/61

These were finding ways to load profiles into AntiMicroX:\
https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/67

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/111

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/pull/85

https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/pull/71

# Configuration
![329136500-e699fc09-145b-4917-9e02-79a09d38ae60](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/37f53c66-5587-4679-a195-bd02ee8f90b0)
![329137422-3946d298-1b3f-4fda-bc91-bf3920c87bbb](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/a6b4e4f7-4a74-4306-a660-993a8bd70fce)
![328068129-4bd24d91-3da9-4076-8a9a-cb3868f018b3](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/07a71a47-baa7-4b86-9e17-c90bbadbd133)

# How profiles are loaded

```

## Issues found

AntiMicroX is a very cool, open source piece of software to use but it is extremely unreliable to use consistently. It often reloads profiles whenever it feels like it and writing scripts for it included very weird workarounds such as killing it to clear and reload the second profile.

A lot of the screws come loose so they will need a more permanent fixture. This includes the buttons plastic ones and the nuts under the joysticks. 

The buttons have an issue with the magnets getting stuck down and "jamming" repeatedly pressing it can fix this issue but it may be necessary to de-magnetise the lower connection with some heat, possibly a soldering iron. Remembering to be careful to not damage the components or melt the plastic. 
Relevant issue: https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/issues/110

## Future ideas

It may be a good idea to look into how to have the controls inputting directly as joystick inputs. That means there is no need for loading profiles at all, future game devs will have to manually configure joystick inputs. 

Another possibility is combining the joystick inputs to one USB so only one profile needs to be loaded on AntiMicroX across the entire board. 
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/81aa8616-6e39-4f7d-bff9-c03c68b7ccdb)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/1d946f2f-6418-4371-bdd7-0d54f33198e1)
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104808327/f8e616dc-961d-4da1-b124-e0d5e5741462)





