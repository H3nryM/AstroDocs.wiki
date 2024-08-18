<h2 align="center">Objective: Instructions for setting up template files in Solidowrks.</h>
***

## Contents
  - [Purpose](#purpose)
  - [Installation](#installation)

***

## <a name="purpose">Purpose</a>

This section provides template files for the team to standardize their drawings and unit systems.

What is a template file in Soldworks?
- Templates are part, drawing, and assembly documents that include user-defined parameters and are the basis for new documents. 
- For example, you can create: A document template using millimeters and another template using inches.
- They are especially useful when creating drawings, so the format of the drawing and title block can be uniform.

Ultimately it will allow you to create parts by simply clicking the template and you do not have to worry about standardizing your document settings with the rest of the team.

If you want to learn more about template files or how to set up your own you can watch the following:
- [SOLIDWORKS: Part and Assembly Templates](https://www.youtube.com/watch?v=EoFSThzNn6k)

***
## Installation

Download the "Customize" File from the shared drive and move it to your "Documents" folder. 

https://drive.google.com/drive/u/0/folders/1TyqiTlcQNLBqTx2K9ws3EZyOtwLVRfE8

Make sure you unzip the file before moving it.

At this point if you want to load existing SOLIDWORKS settings you can go to save/restore settings and select the settings you want to use. My settings are under ~Astrobotics\Customize\Jack082023.sldreg if you want to use those. Or you can continue with the default/current settings. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/b14561b6-52aa-4dc7-828b-e8b9e17b49b5)

Once you have the the settings you want loaded you need to change the file locations in SOLIDWORKS. Go to Tools>Options>File Locations

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/bb778363-40f7-4c96-90cc-2b1ce57a2348)

Use the "Show folders for:" to select the type of template the linked folder is for and use "add..." to choose the relevant folder. 

The following need to be linked to Customize/TEMPLATES
  - Document Templates
  - BOM Templates
  - Custom Property Files
  - Sheet Formats
  - Title Block Table Template
  - Weldment Cut List Templates

For the above you don't need to remove the existing folder links

You need to remove existing link for "Weldment Profiles" and replace it with Customize/weldment profiles

Once you have finished linking the files you need to save your SOLIDWORKS settings by going to save/restore settings. Save the file under a new name and preferably outside the "Customize" folder where you can find it easily.