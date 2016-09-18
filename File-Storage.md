# File Storage
All files that are created with Up Screen are stored in the appdata folder:  
* Windows: C:\Users\<userName>\AppData\Roaming\UpScreen  
* OSX: ~/Library/Application Support/UpScreen  
* Linux $XDG_CONFIG_HOME or ~/.config  

## File storage format
All files are stored in a plain text utf-8 format. json data is converted to strings and then written to files.
All files are read in an then converted to json data.  
.ptl and .pts file types can be opened in a text editor to be viewed.  
.ptl = presentation template layer.    
.pts = presentation template slide.    

## Folder Structure

->UpScreen  
|->media  
|   |->mediaImages (stores all the images - added images are copped here)  
|   |->mediaVideos (stores all the videos - added videos are copped here)  
|->templates  
|   |->layers (stores all the layer templates)  
|   |->slides (stores all the slide templates)  


## Warnings
* Do not remove these folders - the application will crash with out these folders. Only the root folder is checked before reading/writing to them. 
* The folder structure is created when the application starts up.
* in order to fully uninstall the application these folders need to be removed manually.