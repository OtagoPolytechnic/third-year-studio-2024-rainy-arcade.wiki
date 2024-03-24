# Frontend

## Launch Game

From my research, we will be able to launch our games using a bat script and an API post request running locally.
We will need to use the child process node module to execute a .bat file.
Then we will pass in the name of the game for the bat to execute with the post request.

## Alternative _"Deprecated"_

https://stackoverflow.com/questions/3152482/running-exe-from-javascript

After testing out this code it was found to be unsupported on web browsers outside of Internet Explorer.
```js 
var oShell = new ActiveXObject("Shell.Application");
var commandtoRun = "C:\\Windows\\notepad.exe"; 
oShell.ShellExecute(commandtoRun,"","","open","1");
```

ActiveXobject being Internet explorer exclusive lead me to `fileApi` which is the currently supported file reading system on browsers this seems to only support the local fileReading 

