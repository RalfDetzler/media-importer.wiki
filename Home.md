Welcome to the media-importer wiki!
Media-importer provides an easy import of new photos and videos from smartphone, connected via USB. 

# Usage
You right click on the DCIM folder of the connected smartphone in Windows Explorer and select the Context Menu Entry "**Import Media**". All new and newer media files on the smartphone are copied to the Windows Library for photos, organized by year and month.

## Example
A new photo DCIM/IMG_0443.JPG from Nov'2017 is copied to C:\Users\your-user\Pictures\2017\11\IMG_0443.JPG.

# How does it work
Media-Importer then starts the PowerShell script "media-importer.ps1" with the name of the folder. Media-importer then scans all files of the smartphone folder recursively, builds a target filename. The target filename shows into the Windows Photo Library of the user 
