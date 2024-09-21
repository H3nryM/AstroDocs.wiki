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
- For example, you can create a document template using millimeters and another template using inches.
- They are especially useful when creating drawings, so the format of the drawing and title block can be uniform.

Ultimately it will allow you to create parts by simply clicking the template and you do not have to worry about standardizing your document settings with the rest of the team.

If you want to learn more about template files or how to set up your own you can watch the following:
- [SOLIDWORKS: Part and Assembly Templates](https://www.youtube.com/watch?v=EoFSThzNn6k)

***
## Installation
**You must go through the process for setting up the OneDrive before adding template files.**
> That can be found [here](https://github.com/VTAstrobotics/Documentation/wiki/File-Management)

1. Open solidworks and navigate to the gear icon on the start page.

<img src="https://cdn.discordapp.com/attachments/1079061016031268934/1279459058797252679/image.png?ex=66d4849a&is=66d3331a&hm=7c0d1572f8d9fef176ab13766a7ff253ef8f20bc32d15e24ef4310ce3e9fbcc9&" width=75% height=75%>

2. Click the gear (not the drop down) and it will open the following menu. Navigate to file locations.

<img src="https://cdn.discordapp.com/attachments/1079061016031268934/1279460528900804689/image.png?ex=66d485f9&is=66d33479&hm=cef94c3935ee074e8bbc87db240ea4c95e442f62fa948e37bc9fbe7acd45c215&" width=75% height=75%>

3. In the "File Locations" tab you will need to add two file locations for the following:
- Document Templates
- Custom Property Files

Use the "Show folders for:" to select the type of template the linked folder is for and use "add..." to choose the relevant folder. 
> When you open the menu it should default to "Document Templates" so you will only need to go into the drop down menu for "Custom Property Files"

> **Note: You will need to delete the original “Custom Property File” before you are able to add a new one.**

<img src="https://cdn.discordapp.com/attachments/1079061016031268934/1279465003166203994/image.png?ex=66d48a24&is=66d338a4&hm=63d03060bfa0bab36f290e1e53b8d5bd9aa6ba59d4c74743ccc2cd44fa9c20f2&" width=75% height=75%>

The file path you will need to add to each location is: C:\Users\username\OneDrive - Virginia Tech\Documents - Astrobotics CAD Workspace\Additional Resources\Astrobotics SW Custom Settings\Astrobotics Templates

You will need to change the "username" part of the path to match your computer username.

<details><summary>To find your username:</summary>

  1. Press Control + Alt + Delete.

  2. Click Task Manager.

  3. Click Users. Your username will be listed under 'User'. 

> ![](https://gatekeeperhelp.zendesk.com/hc/article_attachments/360089535574/mceclip0.png)

</details>

This video will walk you through how to configure the files:

[![Installing Template Files](https://img.youtube.com/vi/EAWfiTNMI8k/0.jpg)](https://www.youtube.com/watch?v=EAWfiTNMI8k)

4. Once you can see the template files when you press the "New" command, you are done.


***
Additional for Weldments (Not required)

For the above you don't need to remove the existing folder links

You need to remove existing link for "Weldment Profiles" and replace it with Customize/weldment profiles

Once you have finished linking the files you need to save your SOLIDWORKS settings by going to save/restore settings. Save the file under a new name and preferably outside the "Customize" folder where you can find it easily.