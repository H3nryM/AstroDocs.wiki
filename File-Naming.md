<h2 align="center">Objective: Explain the use of our file naming system and its benefits.</h>

***
# Contents
  - [Purpose](#purpose)
  - [Structure](#structure)
    - [SS](#ss)
    - [AA](#aa)
    - [PP](#pp)
    - [II](#ii)
    - [Description](#description)
***
## Purpose
This naming system is meant to simplify finding and communicating about CAD files. Each file is given a unique number that communicates information about the file and makes it easy to find in the file explorer. The rules for making the file name are meant to be simple and flexible. 

***

## Structure
[SS](#ss)-[AA](#aa)-[PP](#pp)-[II](#ii)_[Description](#description)

Using this naming system results in a file that looks like this:

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/367311a1-92c3-4702-92a7-dc66c0683bc5)

(*This example is the Drive/Chassis subsystem from the 2022-2023 season and will be used throughout the CAD documentation because it is awesome*)

Generally this system organizes parts and assemblies by what they are components of.

Example:
01-23-45 is the 45th part of the assembly 01-23-00 which is a subassembly of 01-20-00 which is an main assembly of 01-00-00 which is a subsystem of 00-00-00 the complete robot.

![image](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/2f64d02e-b8e5-407d-98c3-3f315b71b9b0)
***
<details>
<summary>Why it works</summary>
The naming system works because the file explorer sorts files (when you sort by name) in this order

 1. Symbols (eg. ~, -, and _)
 2. Numbers (small to large)
 3. Letters (alphabetical)

</details>

  ### SS

Subsystem Number: 
  - 01: Main scoring 
  - 02: Secondary scoring
  - 03: Drive/Chassis

Each subsystem will get its own folder, but **the subsystem number still needs to be included**.

  ### AA
Assembly Number: The top level assembly for a sub system gets 00. Main assemblies within the top level assembly get 10, 20, 30…. Subassemblies within the main assemblies get non-zero digits in the one's place (eg. 11, 27, 32).

*I recommend making 10 the assembly that best defines the overall shape of the subsystem or that most other assemblies mount to like the frame assembly for the drive system.*

Example:

![Untitled document](https://github.com/VTAstrobotics/PHOENIX/assets/125409836/fbba0815-6d20-4908-835c-110eca4b310b)

Notice how the assembly tree structure (left) is mirrored in the file explorer. *10 points to whomever can tell me the two things I did wrong in this example*
***
<details>
<summary>Stock Parts</summary>
Purchased parts get a vendor number in place of a assembly number.

98 [McMASTER-CARR](https://www.mcmaster.com/)

97 [Andy Mark](https://www.andymark.com/)

96 [Flipsky](https://flipsky.net/collections/e-skateboard)

</details>
  ### PP
Part Number: Each part in an assembly gets its own number. Can be chronological or however makes sense. 

  ### II
Index Number: Used for extraneous circumstances. Leave out if not needed.

Examples:
  - Parts of assemblies being treated as parts, 
  - Different versions of the same part
  - Parts saved in different formats(.stp, .DXF, .PDF, etc.)
***
  ### Description
The description is there to tell people what a file is without opening it. A description does not need to be unique as long as this doesn't interfere with clarity.

Rules:
  - Descriptions cannot include "-" or spaces. Use "_" for spaces

  - Always put an "_" between the part (or index) number and the description

  - Keep descriptions short two to four words/numbers so they will fit in tables and title blocks. 
***
Recommendations:
  - The description should be a plane English description of the file that anyone with a reasonable technical background can understand (eg. BASE_PLATE or M4_SOCKET_HEAD)
  - All letters should be uppercase unless that would interfere with the meaning (eg mm, in, or letters in stock numbers) 
  - You do not need to include what assembly or subsystem the file is related to as this should be taken care of by the number.
  - For stock parts include the stock number at the end of the description for redundancy. 
