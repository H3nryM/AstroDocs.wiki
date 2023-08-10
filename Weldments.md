<h2 align="center">Objective: Provide ways to make using SOLIDWORKS faster and easier.</h>

***
# Contents
  - [What and Why?](#what-and-why)
  - [Sketch](#sketch)
  - [Creating Weldment](#creating-weldment)
  - [Custom Profiles](#custom-profiles)

  ## What and Why?

Weldments are for designing frame made from tubes of a common cross section. Using weldments makes it easier to design these frames because you can rough out the frame shape and make all the component members in one part. This improves performance in addition to making design easier. Drawings of weldment parts can also have a cut list table listing what stock to cut and to what lengths to cut it to. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/b9a4aa2a-5b9c-4a67-80da-7859fbfe624e)

  ## Sketch
Use Ctrl-Tab to quickly switch between open models. Hitting Ctrl-Tab and releasing will switch to the last open model. Holding down Ctrl opens this window where you can hit Tab to cycle through all the open models or click the one you want. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/8ad9021a-c54e-41a7-9cc8-5dcbea84bd5f)

  ## Creating Weldment
Always use the "from midplane" option when making the first extrusion of a part. This automatically gives you a midplane which can make mating things in assemblies easier. If you center the first sketch around the origin you can start with up to 3 midplanes. 

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/be908ac6-4e70-42d9-bcbb-e4ee2371fdcf)

![image](https://github.com/VTAstrobotics/Documentation/assets/125409836/bd988b7b-8ce1-4138-8b54-5050d7b103d3)

  ## Custom Profiles
Never use the "fix" option to lock a part or assembly in place when making an assembly. Instead use coincident mates between the reference planes (front, right, top) of the component and the assembly. This ensures that all the standard view orientations are correct and makes it easier to import the assembly into other assemblies.
