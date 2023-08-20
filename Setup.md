<h2 align="center">Objective: Instructions for setting up SOLIDWORKS.</h>

***
# Contents
  - [Installing SOLIDWORKS](#installing-solidworks)
  - [3D Experience Setup](#3d-experience-setup)
  - [Template Files](#template-files)

  ## Installing SOLIDWORKS



  ## 3D Experience Setup


  ## Template Files

Download the "~Astrobotics" File from the shared drive and move it to your "Documents" folder. 

https://drive.google.com/drive/folders/1E0RtIVn3rhWKk7ONidSTAviJHxnrk0SF?usp=drive_link 

At this point if you want to load existing SOLIDWORKS settings you can go to save/restore settings and select the settings you want to use. My settings are under ~Astrobotics\Customize\Jack082023.sldreg if you want to use those. Or you can continue with the default/current settings. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/b14561b6-52aa-4dc7-828b-e8b9e17b49b5)

Once you have the the settings you want loaded you need to change the file locations in SOLIDWORKS. Go to Tools>Options>File Locations

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/bb778363-40f7-4c96-90cc-2b1ce57a2348)

Use the "Show folders for:" to select the type of template the linked folder is for and use "add..." to choose the relevant folder. 

The following need to be linked to ~Astrobotics/Customize/TEMPLATES
  - Document Templates
  - BOM Templates
  - Custom Property Files
  - Sheet Formats
  - Title Block Table Template
  - Weldment Cut List Templates

For the above you don't need to remove the existing folder links

You need to remove existing link for "Weldment Profiles" and replace it with ~Astrobotics/Customize/weldment profiles

Once you have finished linking the files you need to save your SOLIDWORKS settings by going to save/restore settings. Save the file under a new name and preferably outside the ~Astrobotics folder where you can find it easily.