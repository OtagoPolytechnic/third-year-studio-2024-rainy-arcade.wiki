# The Api has to requests: 
- The first request is to get all games paths from a folder.
```
.
└── react-arcade/assets/test/
    ├── game1/
    │   ├── game1.exe
    │   ├── picture.png
    │   └── people.txt
    ├── game2/
    │   ├── game2.exe
    │   ├── picture.png
    │   └── people.txt
    └── game3/
        ├── game3.exe
        ├── picture.png
        └── people.txt
```
The request to the link is /getGames

The response will be  a json object that will look like such
```json

{
   "path: "./react-arcade/assets/test",
   "games": {
     "game": "Game1", //This will be named based off the folder
     "folderContents": [
         "game1.exe",
         "picture.png",
         "people.txt"
      ],
    "exepath": "game1.exe",
   },
    "game": "Game2",
    ....
}

```

The second request which is a post request /executeShortcut
We will send in this request a path which it will then run. 

I have setup an environment file for the backend it contains the repo path which is used in the api for setting the working directory.

```
REPO_DIRECTORY="D:/third-year-studio-2024-rainy-arcade" 
PORT=3001
```
