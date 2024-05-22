## File Change Handlers
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/67307343-ac62-4d9e-ad54-c09e409c2a6b)


### Description:
These functions handle the change events for the file inputs. When a file is selected, the corresponding state variable (zipFile or imageFile) is updated with the selected file.

## Form Submission Handler
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/51c2a2b6-a67d-4d41-a28d-307b47e6ec50)

### Description:
This function handles the form submission. It prevents the default form submission behaviour, checks if both files are selected, and then calls sendFiles to upload the files and sendData to send the form data.

## Sending Files to the Server

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/ec347e2e-36b5-4c8a-b2dd-a6d48717a1cd)

### Description:
This function constructs a FormData object containing the form inputs and files and then sends it to the upload server using a POST request.

##  Sending Data to the Serial Server
![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/60e64deb-b994-4ee5-8869-19e651911ef2)

### Description:
This function sends the formatted data (developer name and game name combined, along with the colour) to the data send server using a POST request.

## Rendering the App Component

![image](https://github.com/OtagoPolytechnic/third-year-studio-2024-rainy-arcade/assets/83677440/18193ce5-6599-4868-a6bb-dcfa2d27f889)


### Description:
The App component renders the main UI of the application, which includes:

* Instructions for the user.
* ZipUploader and ImageUploader components for selecting files.
* Conditional rendering to display selected file names and sizes.
* Form component to collect the rest of the user input and handle the form submission.