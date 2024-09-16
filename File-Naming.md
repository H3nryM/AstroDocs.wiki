<h2 align="center">Objective: Explain the use of our file naming system and its benefits.</h>

***
# Contents
  - [Purpose](#purpose)
  - [Structure](#structure)

***
## Purpose
This naming system is meant to simplify finding and communicating about CAD files. Each file is given a unique number that communicates information about the file and makes it easy to find in the file explorer. The rules for making the file name are meant to be simple and flexible. 

***

## Structure
Every file should follow the following structure:

**`SS-AA-PP-II_Description`**
***

### What does each part stand for?
- SS: Subsystem
  > 00 = Overall System

  > 01 = Dig

  > 02 = Dump

  > 03 = Drive/Chassis

- AA: Assembly number
  - This should start with the number 10, 20, 30 ... ect.
  - The part number should be 00 for assemblies.
  - When there is an assembly with one of those assemblies they should follow 11, 12, 13.
 
  > Example: 01-10-00_EXAMPLE is the first assembly of the Dig subsystem

  > 01-11-00_EXAMPLE Would be the first sub-assembly in the 01-10-00
  
  > 01-11-01_EXAMPLE Would be the first part in the sub-assembly

- PP: Part number
  - This should start with the number 01 and go sequentially up as you add more parts into the assemblie.
  - So, 03-10-01_EXAMPLE, 03-10-02_EXAMPLE, 03-10-01_EXAMPLE, ect.

- II: Identification number
  - This should only be used when there is something that can't be captured with the rest of the numbers
  - Like a mirror version of a part or a different file type (DXF, STL, ect.)
  - It can be left off otherwise

- Description
  - It should have a "_" before the description and should have no spaces.
  - "_" should be used instead of spaces
  - Keep descriptions short two to four words/numbers so they will fit in tables and title blocks. 
  - For example, the first part of the first assembly in the drive chassi should be 03-10-01_EXAMPLE

***

Using this naming system results in a file that looks like this:

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/367311a1-92c3-4702-92a7-dc66c0683bc5)

(*This example is the Drive/Chassis subsystem from the 2022-2023 season and will be used throughout the CAD documentation because it is awesome*)

Generally this system organizes parts and assemblies by what they are components of.

Example:
01-23-45 is the 45th part of the assembly 01-23-00 which is a subassembly of 01-20-00 which is an main assembly of 01-00-00 which is a subsystem of 00-00-00 the complete robot.

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/2f64d02e-b8e5-407d-98c3-3f315b71b9b0)

## Why it works?
The naming system works because the file explorer sorts files (when you sort by name) in this order

 1. Symbols (eg. ~, -, and _)
 2. Numbers (small to large)
 3. Letters (alphabetical)

</details>

Example:

![Untitled document](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/fbba0815-6d20-4908-835c-110eca4b310b)

Notice how the assembly tree structure (left) is mirrored in the file explorer. *10 points to whomever can tell me the two things I did wrong in this example*
***
<details>
<summary>Stock Parts</summary>

98 [McMASTER-CARR](https://www.mcmaster.com/)

97 [Andy Mark](https://www.andymark.com/)

96 [Flipsky](https://flipsky.net/collections/e-skateboard)

Recommendations:
  - The description should be a plane English description of the file that anyone with a reasonable technical background can understand (eg. BASE_PLATE or M4_SOCKET_HEAD)
  - All letters should be uppercase unless that would interfere with the meaning (eg mm, in, or letters in stock numbers) 
  - You do not need to include what assembly or subsystem the file is related to as this should be taken care of by the number.
  - For stock parts include the stock number at the end of the description for redundancy. 
