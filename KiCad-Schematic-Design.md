<h2 align="center">Objective: To provide a brief tutorial on how to use KiCAD schematic editor.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Content](#KiCad-Overview)
  - [Installing KiCad](#Installing-KiCad)
  - [Importing Components into KiCad](#Importing-Components-into-KiCad)
  - [Using Components in KiCad](#Using-Components-in-KiCad)
  - [Schematic Tips](#Schematic-Tips)

# Prerequisites
None
# KiCad Overview
KiCad is a electrical CAD software with both schematic and PCB capability. As a general rule, it is not used very often in industry, but for our purposes it is functional, bthereeing the best free electrical software out. It's main advantage is that it is effective and free, capable of doing all we need it to do (describe electrical systems and output gerber and drill files for PCB creation).

# Installing KiCad
Go to the following website to download KiCad based on your operating system, and run the .exe file that it downloads to install it:
https://www.kicad.org/download/

From there, run KiCad and open a new project using the file button at the top left of the screen.

# Importing Components into KiCad
While KiCad does have a wealth of preexisting components already present in it's library, if designing your own schematic, you will almost certainly need to import additional parts (hence this discussion).

1. The first step is find the seller website of the part you are looking for. An example website is shown below:
https://www.digikey.com/en/products/detail/texas-instruments/LM358AN-NOPB/54928  

From there, find where EDA/CAD models are located (with the example above, it should be directly under the datasheet link). 

2. Click that link and then select the download format. To my knowledge, the snapMagic vs Ultralibrarian does not make much difference in the download, so use either of them. From there, select KiCad v6+, and then hit download.

Note that at the exact location of these buttons and some of the options may be different dependent on the vendor (and some might not have any of these options at all, especially if they are already a PCB, as with some CAN modules). 

3. 

# Using Components in KiCad


# Schematic Tips
1. Use different analog and digital grounds.

2. If there are too many components in your schematic, consider having a high level schematic, and several lower level schematics to make it easier to handle. You can use input/output arrows to indicate this.
