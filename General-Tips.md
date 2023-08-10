<h2 align="center">Objective: Provide good SOLIDWORKS practices to make parts load faster.</h>

***
# Contents
  - [Ctrl-Q](#ctrl-q)
  - [Ctrl-Tab](#ctrl-tab)
  - [Midplanes](#midplanes)
  - [Don't use "fix"](#dontusefix)
  - [Mouse Gestures](#mousegestures)
  - [Keyboard Commands](#keyboardcommands)

  ## Ctrl-Q
Whenever a something looks wrong with a model hit Ctrl-Q. This is by default bound to "force rebuild" which means it will make SOLIDWORKS rethink the model. 

Some common uses:
  - Things showing as under defined when they shouldn't be
  - Unexpectedly broken mates
  - Models not updating when features or mates are changed. 

  ## Ctrl-Tab
Use Ctrl-Tab to quickly switch between open models. Hitting Ctrl-Tab and releasing will switch to the last open model. Holding down Ctrl opens this window where you can hit Tab to cycle through all the open models or click the one you want. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/8ad9021a-c54e-41a7-9cc8-5dcbea84bd5f)

  ## Midplanes
Always use the "from midplane" option when making the first extrusion of a part. This automatically gives you a midplane which can make mating things in assemblies easier. If you center the first sketch around the origin you can start with up to 3 midplanes. 

  ## Don't use "fix"
Never use the "fix" option to lock a part or assembly in place when making an assembly. Instead use coincident mates between the reference planes (front, right, top) of the component and the assembly. This ensures that all the standard view orientations are correct and makes it easier to import the assembly into other assemblies.
  
  ### Mouse Gestures



  ## Getting Files from Suppliers

