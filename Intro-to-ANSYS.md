<h2 align="center">Objective: To provide a documentation page template.</h>

***
# Intro to ANSYS
### Contents
- [Prerequisites](#prerequisites)
- [Content](#no-spaces-in-tag)

## Prerequisites
To understand the content on this page, you should know how to
- Install ANSYS
- Have an understanding of Solidworks
- Taken material science and deforms (anyone can press buttons, to get meaningful results you should have an understanding of the principals and models behinds what you are doing)

## Where to Start
- The best resource is this free course by Cornell hosted on edX.
  - [https://www.edx.org/course/a-hands-on-introduction-to-engineering-simulations](https://www.edx.org/course/a-hands-on-introduction-to-engineering-simulations)
  - You do not need to do CFD
- Another great resource for being able to justify your models: 
  - [https://ocw.mit.edu/courses/18-086-mathematical-methods-for-engineers-ii-spring-2006/](https://ocw.mit.edu/courses/18-086-mathematical-methods-for-engineers-ii-spring-2006/)

**Both of these are really going to set you apart compared to other students at the same grade level.**
***
## Getting Started
**- You should do the Cornell course first before continuing.**

***
### Simulation Intro
File Setup
- Best practice is to run all studies locally so large files are not reading/writing across the network.
- In a root directory of your local machine create a folder named “FEA Temp”

Starting Simulation
- To start simulation first start ANSYS

***
### Modeling for Analysis
- Weldments are modeled as a single part file

<img src="https://i.imgur.com/5KKadAN.png" width=50% height=50%>

- Within an FEA weldment, components are connected together with welds
  - Fillet welds are modeled as chamfers with leg lengths equal to the weld size
  - Use the Chamfer feature to create filet welds

<img src="https://i.imgur.com/77SL0cJ.png" width=50% height=50%>

- Add gaps between components that contact one another. Gaps should be modeled at .0625 in.
  - Without gaps the individual components are connected not only at the welds, but also across the respective plate thickness – not representative of the actual component
  - Unless data supports otherwise, welds are modeled with no penetration as a conservative approach

<img src="https://i.imgur.com/WuW1saD.png" width=25% height=25%>

- Once all the features of the weldment have been completed, the model should be one Solid Body
  - Checking for short edges smaller than the minimum gap size in the part, (Tools->Evaluate->Check), will ensure proper aspect ratios after meshing

***

### Material Property
- Make sure you select the appropriate material property that represents the intended stock material.
  - Check for yield strength, modulus of elasticity, ect.

- To apply materials click on the apply material button on the tool bar, or right click on the part from the simulation tree.

***

### Basic Load Types