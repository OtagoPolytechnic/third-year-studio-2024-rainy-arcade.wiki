`const handleZipFileChange = (event) => {`
    `const file = event.target.files[0];`
    `if (file) {`
        `setZipFile(file);`
    `}`
`};`

`const handleImageFileChange = (event) => {`
    `const file = event.target.files[0];`
    `if (file) {`
        `setImageFile(file);`
    `}`
`};`

### Description:
These functions handle the change events for the file inputs. When a file is selected, the corresponding state variable (zipFile or imageFile) is updated with the selected file.