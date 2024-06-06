## Overview of the Backend
The Arcade Backend was designed to allow for us to execute applications locally on the machine while using a react application and getting data from the games folder E.g Game.exe path for launching the game, Game Image path this will be used on the frontend to show how the game looks.

## Arcade Backend Setup
1. Run `npm i`
2. Create .env file in arcadebackend's root directory 
3. I have setup an environment file for the backend it contains the repo path which is used in the api for setting the working directory.
```
PORT=YourPortNumber #e.g 3001
REPO_DIRECTORY="DirectoryOftheRepository" #e.g "C:/third-year-studio-2024-rainy-arcade"
```

## GetGames
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104363831/a37c225b-2d83-471f-9d1a-ee120602ef3e)

The following route will handle the collecting of Games, Imgs and there Control Layout settings. /getGames
- It will check if a legal esrb rating has been provided if it hasnt it will return a 400 Response
- It will iterate through the ESRB ratings in the Move folder
- If the previous iteration in the loop was the same ESRB rating it will break out of the loop early
- The specific ESRB will have all of its contents read looking for folders that will contain games
- Then it will iterate through the games it has recieved from that folder.
- Once More it will iterate through the last subfolder for the game in this folder it will look for files ending in .exe
- We will then filter the .exe to make sure it is not a crashhandlers exe and return the path for the Games.exe
- Then all of the data gathered will be put into an object {game: game, folderContents: gameContents.map(content => content.name), exepath: exepath, antiMicroPath:${rating}/${game}}

## LaunchGame
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/104363831/0eee5e81-4404-4ebe-b682-9d52ef4060f8)

This Route will handle Launching the Games it also contains unused code for loading the AntiMicro Script which is currently not in use
- The first thing that will be checked is a guard clause checking if there is already an instance running if so it will return Code 500
- It will then check if all parameters have been provided if not it will return an error
- This is where we would then run the anti Microscript
- We will execute the game from the given path which will have been provided through the request
- The request will then stay active while the game is in play
- When the gamecloses it will  reset the boolean so a new game can open.

### AntiMicro Script

