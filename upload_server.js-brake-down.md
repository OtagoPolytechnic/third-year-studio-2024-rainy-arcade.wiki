## Directory Creation Utility
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/24ef596c-1eee-49c2-a133-7d1f91509c7d)

### Description:
The checkAndCreateDir function checks if a directory exists, and if not, creates it. The recursive option ensures that any necessary parent directories are also created.

## Configuring Multer for File Storage
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/be5a4ed5-824c-4a5e-ae52-b298ce691b4d)
### Description:
This block configures multer to store uploaded files in the uploads directory. The filename option ensures that the original file name is preserved. The upload middleware is set up to accept one .zip file and one image file.

##  Handling File Uploads and Processing

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/bf213b24-559e-4ea6-ab8c-707cecadb8e3)

### Description:
This route handles file uploads and processing:

* It uses the upload middleware to handle the incoming files.
* If there's an error with the upload, it sends a 500 response with the error message.
* Extracts additional form data from the request body.
* Constructs directories based on the ESRB rating and game name.
* Writes the game details to a text file in the appropriate directory.
* Extracts the contents of the uploaded .zip file to the game directory.
* Moves the image file to the game directory and deletes the original uploaded .zip file.
* Sends a success response once everything is done.


