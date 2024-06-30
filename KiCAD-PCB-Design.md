<h2 align="center">Objective: To Describe how to use KiCAD PCB editor.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [KiCad PCB Basics](#KiCad-PCB-basics)
  - [Importing Footprints](#Importing-Footprints)
  - [Assigning Footprints](#Assigning-Footprints)
  - [Using PCB Editor](#PCB-Editor)
# Prerequisites
[[KiCad Schematic Design]]
# KiCad PCB Basics
While it is possible to manually manage the creation of a PCB entirely manually, doing everything yourself, it is also possible to integrate everything together with the schematic in order to save time, reduce error and make it easier to edit. This section is dedicated to that latter process, involving the modification of some schematics slightly to enable them to forward edit the PCBs. 

## Importing-Footprints
1. When you downloaded and extracted the schematic symbol, you should also have downloaded the footprint for that specific part as well. When extracted it should remain in a very similar location to the symbol's.

2. Adjacent to symbol library browser at the top of the schematic, open footprint editor. From there, you should hit import from file at the top left. The footprint should now be visible.

3. If you already have a footprint library created for the project skip this step. If not, you should, under file, create a new local library (global might work on your end, but not on mine) where you can store the imported footprint. 

4. Hit save as, and select the created library as where you want to store the footprint. 

## Assigning-Footprints
Adjacent to the simulator button there is an assigning footprints button. Once you click that button, you will see three list. The one on the left is the one with all the footprint libraries, whereas the one on the right shows all the footprints in the selected library. The list in the center is the list with all the components from the schematic whose footprints need to be assigned. To assign a footprint, select the part from the middle list, then the footprint from the list on the right, then hit ok.

## PCB Editor
### Choosing the Number of Layers
To choose the number of layers on your schematic, you should go to File -> Board Setup. From there, navigate to Physical Stackup and at the top there should be an option to select the number of copper layers that you want in your PCB. Meanwhile, in Board Editor Layers you can decide which layers you want to be signals, which you want to be power planes, as well as their names. I suggest taking a look at [[PCB Intro and Tips]] for more information about layers. 

### General Tools


### Updating PCB from Schematic

