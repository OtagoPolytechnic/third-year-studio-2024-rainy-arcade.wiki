## Setting Up the Express Application and Initializing the Serial Port
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/d96ad55c-db74-475e-9339-d78294c17bed)
### Description:
This code sets up the Express app to listen on port 3002, using middleware to handle JSON data and enable CORS. It also initializes the serial port on COM5 with a baud rate of 115200 and logs any errors that occur during serial communication.

##  Handling Data Reception and Sending Over Serial Port

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/0f3f94a7-b77a-4dbe-935b-65eaa8715b78)
This route handles POST requests to /data-send:

* Extracts the name and colour from the request body.
* Logs the formatted message to the console.
* Prepares two messages: color_message and name_message.
* Sends the color_message over the serial port.
* Waits for 1 second using the sleep function.
* Sends the name_message over the serial port.
* If any errors occur during writing, they are logged to the console.
* Sends a response back to the client indicating that the data has been sent successfully.