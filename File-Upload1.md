# Overview of the System
The Server upload is designed to handle user input, manage file uploads, process the uploaded data, and communicate the processed information over a serial port. The system is divided into three main components: a React-based front-end, an upload server, and a data send server.
## Front-End User Interface
The front end, built with React, provides an interface for developers to input details about their game project. Users can fill in fields for developer name, game name, ESRB rating, controller type, cover art and select a colour for the matrix display. Additionally, the interface allows users to upload their game in a .zip file containing all parts of their game. Once the form is filled out and the files are selected, the user submits the form, triggering the back-end processing.
## File Upload and Processing
The upload server, implemented using Node.js and Express, handles the files uploaded from the front end. Using Multer, the server stores the uploaded .zip and image files in a designated directory. The server then extracts the contents of the .zip file to a specific directory based on the ESRB rating and game name. It also creates a text file containing the game details and moves the image file to the same directory. The script also handles file management putting all the game components and artwork into a folder labelled with their game name. 
## Serial Communication
The data send server, also built with Node.js and Express, is responsible for sending the processed data over a serial port. When the user submits the form, the front end sends the combined data (developer name, game name, and selected colour) to this server. The server formats the data into specific messages and sends these messages over a serial port to an Arduino device. The Arduino then takes that data then displays the developer's name and game name to the led matrix.

# App.js code brake down

## File Change Handlers
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/67307343-ac62-4d9e-ad54-c09e409c2a6b)



These functions handle the change events for the file inputs. When a file is selected, the corresponding state variable (zipFile or imageFile) is updated with the selected file.

## Form Submission Handler
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/51c2a2b6-a67d-4d41-a28d-307b47e6ec50)


This function handles the form submission. It prevents the default form submission behaviour, checks if both files are selected, and then calls sendFiles to upload the files and sendData to send the form data.

## Sending Files to the Server

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/ec347e2e-36b5-4c8a-b2dd-a6d48717a1cd)


This function constructs a FormData object containing the form inputs and files and then sends it to the upload server using a POST request.

##  Sending Data to the Serial Server
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/60e64deb-b994-4ee5-8869-19e651911ef2)

This function sends the formatted data (developer name and game name combined, along with the colour) to the data send server using a POST request.

## Rendering the App Component

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/18193ce5-6599-4868-a6bb-dcfa2d27f889)



The App component renders the main UI of the application, which includes:

* Instructions for the user.
* ZipUploader and ImageUploader components for selecting files.
* Conditional rendering to display selected file names and sizes.
* Form component to collect the rest of the user input and handle the form submission.

# Upload_server.js brake down

## Directory Creation Utility
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/24ef596c-1eee-49c2-a133-7d1f91509c7d)


The checkAndCreateDir function checks if a directory exists, and if not, creates it. The recursive option ensures that any necessary parent directories are also created.

## Configuring Multer for File Storage
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/be5a4ed5-824c-4a5e-ae52-b298ce691b4d)

This block configures multer to store uploaded files in the uploads directory. The filename option ensures that the original file name is preserved. The upload middleware is set up to accept one .zip file and one image file.

##  Handling File Uploads and Processing

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/bf213b24-559e-4ea6-ab8c-707cecadb8e3)


This route handles file uploads and processing:

* It uses the upload middleware to handle the incoming files.
* If there's an error with the upload, it sends a 500 response with the error message.
* Extracts additional form data from the request body.
* Constructs directories based on the ESRB rating and game name.
* Writes the game details to a text file in the appropriate directory.
* Extracts the contents of the uploaded .zip file to the game directory.
* Moves the image file to the game directory and deletes the original uploaded .zip file.
* Sends a successful response once everything is done.

# Data‐send.js brake down
## Setting Up the Express Application and Initializing the Serial Port
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/d96ad55c-db74-475e-9339-d78294c17bed)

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