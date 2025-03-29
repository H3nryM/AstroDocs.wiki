<h2 align="center">Objective: To document using the FLOW water jet at the AEDL.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Before you go](#before-you-go)
  - [Booking time](#booking-time)
  - [Stuff to bring](#stuff-to-bring)
- [Setup](#setup)
  - [Machine setup](#machine-setup)
  - [Abrasive setup](#abrasive-setup)
    - [Load the abrasive](#load-the-abrasive)
    - [Seal the hopper](#seal-the-hopper)
  - [FlowPATH](#flowpath)
  - [FlowCUT](#flowcut)
- [Cutting](#cutting)
- [Postprocessing](#postprocessing)
- [Shutting down](#shutting-down)
- [Tips](#tips)

***

# Prerequisites
    You must be Ware Lab machine shop certified (preferably Hurco too). Then, you may be trained and approved to use the water jet.

Once you are given access to the FLOW water jet, refer to this page to help remember how to use it.

Also, there is a [training manual by other Ware Lab teams](https://docs.google.com/document/d/1pr9Ws_DVR7j11u15VdsV0Mt4YE1oI73gxyzDyBHe6Bo/edit?usp=drive_link) that this page expands upon.

Consider watching [my video walkthrough](https://youtu.be/7DNuODGEeWE) on YouTube. It does not show a lot of the setup, so you will still need this document.

***

# Before you go
## Booking time
The water jet, currently, is subject to reservations shown on [this calendar](https://outlook.office365.com/calendar/published/e269c2b152cc4793a4a2d3c7a3c707a4@vt.edu/0423b449bd51496cb0b83fcbb9ce54ea9872188882869202095/calendar.html).

To make a reservation, email the AEDL manager, [Bob Schoner](https://www.aoe.vt.edu/people/staff/bob-schoner.html) (bschoner56@vt.edu) with the Ware Lab manager [Dewey Spangler](https://eng.vt.edu/about/biographies/dewey-spangler.html) (spangler@vt.edu) and Ware Lab assistant manager [Phillip Ratcliff](https://eng.vt.edu/about/biographies/phillip-ratcliff.html) (pratclif@vt.edu) cc'd. The email should just be a day and time window that is available on [the calendar](https://outlook.office365.com/calendar/published/e269c2b152cc4793a4a2d3c7a3c707a4@vt.edu/0423b449bd51496cb0b83fcbb9ce54ea9872188882869202095/calendar.html). It should also include the type of material you are cutting, grade and thickness. 

Example: 0.125" 6061 Aluminum.

## Stuff to bring
- Your water jet badge
- Safety glasses
- Material to cut (handle with gloves)
- Flash drive with your DXF(s) **(know the units that it was/they were exported in)**

***

# Setup
> You can reference [the aforementioned training manual by other Ware Lab teams](https://docs.google.com/document/d/1pr9Ws_DVR7j11u15VdsV0Mt4YE1oI73gxyzDyBHe6Bo/edit?usp=drive_link), but it may be out of date. **DO NOT DO STEP 6.** 

First, sign in on the sign-in sheet. Located near the electrical panel.
1. Raise the (upper left) switch to the ON position. (Do not turn OFF after use, this remains ON)
2. Raise the (lower left) switch to the ON position. (Do not turn OFF after use, this remains ON)
3. Turn the (upper right) switch to the ON position. Please turn it carefully because it is already breaking from students turning it past the ON position.
4. Turn the switch on the back of the water jet to the ON position.
5. Turn the water and air valve to the OPEN position. (Do not turn the **air** valve OFF after use, this remains ON)

<img src="https://i.imgur.com/nOo6ehc.png" width=75% height=75%>

***

## Abrasive setup
1. Look into the abrasive hopper to see how much material is in it. If you need more, [load the abrasive hopper](#load-the-abrasive). If not, [seal the abrasive hopper](#seal-the-hopper).

> Note: If the abrasive gets **low** (not even empty), **you will damage the machine.**

> How do I know if I need more?
Simple. Is it filled almost to the top (leave 3" from the top)? If yes, then you don't need more. Otherwise, fill it.

> During long cuts (> 1hr), stop it and refill it. It's so easy to stop and restart, there is no excuse. To stop and start a program mid cut, refer to the [cutting](#cutting) section.

### Load the abrasive
1. First, note that you are using a bag of garnet on the sign-in sheet.

2. If the hopper is sealed, turn the air valve to depressurize it. Hold the lid by its handle so it doesn't fall.

3. Pour a bag of garnet into the hopper. They are currently in a pile in the corner. 

> Note: Make sure to use the garnet is poured through the screen to prevent clogging.

> Note: Since they are 55 lbs each, you could put one on the rolling chair to help you. **If you overfill the hopper, you will have a bad time.** Be careful to fill it with enough room to seal it.

4. Brush any excess garnet from the top into the hopper.

### Seal the hopper
1. Lift the lid by its handle. Shake or brush any remaining garnet off of it, otherwise you will not get a good seal.

2. With the lid centered at the top, turn the air valve back on to pressurize the hopper.

<img src="https://i.imgur.com/yZ9gbn4.png" width=33% height=33%>

***

## FlowPATH

> The official documentation can be found here: [FlowPATH Manual](https://drive.google.com/file/d/13osQ3uKPY7iCbOlPZpHOg0VRppebwCK5/view?usp=drive_link)

1. Plug in your flash drive to the computer with your DXF files. Ideally, they should have the units that they were exported in their file name.

2. Launch FlowPATH.

3. Before you open the DXF file, select the right system of units (Imperial or SI) by choosing "Inch" or "Millimeter" in the bottom left corner of FlowPATH (reference figure below).

4. Open your DXF using `File -> Open`. It is now being interpreted in whatever unit you selected. If your DXF was exported in centimeters, you will need to select "Millimeter" and then scale accordingly

> Note: To scale a dxf select all of the lines in your part. You can click and drag a box around it or click on the button at the top of FlowPATH that selects all cut lines. Now, at the right side of your screen, select "Scale by factor" and enter your factor. 

5. Understand the workspace lines.
* The red-dotted square is the maximum cutting area (i.e. the table size ~51x51”).
* The white grid squares (2”x 2”) represent the current coordinate system. **Bottom left is (0,0)**
* Solid lines are cut paths (various colors)
* Blue dotted lines are transverse (non-cutting) paths

6. Select all (Ctrl+A) and move (right menu bar) the part model to bottom left corner of white grid with ~0.1-0.25” of clearance along X and Y axes. 

> Note: You will need to follow the instructions in the command window after selecting the command

7. Delete all unnecessary lines and comments imported with the .dxf.

8. OPTIONAL:  For small, thin, or long parts, tabs should be added to ensure the parts don’t deflect while being cut, rotate upward into the trajectory of the cutting nozzle, or fall into the catch tank.  If in doubt, always add tabs to the part to prevent expensive machine damage.  Add tabs to your part by first clicking on the Draw Tab Lines icon, then the Snap Nearest icon on the left hand side of the screen.
* Click along an outside edge to place the tab, and make sure that the tab is facing the proper direction 
* If the color of the tab cut lines are not consistent with all other cut lines, the following section on adjusting cutting speeds will correct this

9. Select all cut lines using the button at the top of the screen. Then, choose the intensity of cut by clicking a preset at the bottom left. I used magenta (80) for 1/16" and 1/8" 6061 aluminum.

10. Select all cut lines again, This time, click the AutoPath (AP) button on the right side of the screen.

> Note: To change the side of the line the path is cutting, go to `Preprocess -> Auto Path Settings`. Then switch offset type.

> Note: To change the direction of the lead in go to  `Lead-in/lead-out properties` on the left toolbar. Change the lead-in angle, +/- 180 will reverse the current direction.

11. Export (`Ctrl + E` or `File -> Export Path As...`) your path as a `.ord` file. Save to either the `Desktop -> Astro` folder or to your flash drive. The upside of saving to the desktop is that you can unplug your flash drive and the file will probably be there next time for anyone to use. The downside is that someone might delete it.

<img src="https://i.imgur.com/elh4dry.png" width=75% height=75%>

## FlowCUT
Launch FlowCUT and open your path (`.ord` file).

Confirm that all three green buttons on the computer (beneath the screen) are illuminated. If the "driver power" one is not illuminated, push it once. Confirm that no red emergency stop buttons are depressed.

Click on the XY home button and select "Go to machine home" to go to the machine's preset home. It will zero off of its limit switches, so this is a critical step.

Now, with the machine in LOW JOG MODE, raise the Z axis using the page up (`pg up`) button on the keyboard until it is definitely above your material. Now you may use high jog mode to move the XY axes to find a zero position. Use the arrow keys to move XY. You will see this movement on FlowCUT as a trail of red circles.

Once you have found your home, select the same XY home button on the FlowCUT GUI. Choose `Set current position as user home`. This will set your X, Y, and Z positions as the home position. Your Z should still be too high.

Now, verify your home by moving the head using the arrow keys to trace the profile. Confirm that the entire part fits on your material and that it does not interfere with clamps or weights on your material at any point. If not, I recommend selecting the XY home button and `Go to user-defined home`. Now, move your XY position to fix the issue you found. Repeat this until you have found an appropriate XY home position.

To set your Z home, locate the Z home piece of metal. This piece's thickness is the gap recommended between the tool head and the material. In LOW JOG MODE, lower your Z axis until it is quite close to the material. Try to slide the Z-setting piece underneath the tool head. It should not fit. Tap `pg up` and continue trying to slide the Z-setting piece underneath the tool head. Once you can, you have located your Z-home. Set the home once again using the exact same procedure as before.

> Note: Do NOT lower the Z axis with the Z-setting piece directly underneath it. This can shove the tool head up in the machine, which can mean the machine's hard stop does not allow you to get low enough to reach the material. To fix it, you have to open the tool head, remove this piece, and mount it in a vice to slide these rings on it back to their proper location. Ask Bob for help because you are not allowed to do this.



# Cutting
Put on the required PPE:
- Eye protection
- Hearing protection
- Gloves
- Respirator (if cutting composites)

Note: Make sure pressure is set to 50 psi MAX or 15 psi MIN. 

To adjust the pressure, adjust the knob on the pump itself. Ensure the pump is running as you do this.

While it's cutting, monitor the machine. If anything goes wrong, **spacebar is your stop button.** You can also press either of the two big red emergency stop buttons (one on the machine, one on the computer).

To restart it, it's something like `Cutting->Cut from a point` and then just click where you want to start. I always wait until it finishes the feature and then restart it on the next travel line.

# Postprocessing
Use the hose to wash the abrasive material right off.

Then, deburr edges with a deburring tool.

# Shutting down
Reverse the [Setup](#Setup) steps. Write the displayed number of machine hours (look for the dial on the electrical box).
<details>
  <summary>Machine Shutdown Steps</summary>

1. In FlowCUT, move the cutting head to the machine home and the Z-axis to its home.
2. Place the orange silicon mat under the waterjet cutting head.
3. Shut down the computer.
4. Turn the switch on the back of the water jet to the ON position.
5. Turn the (upper right) switch to the OFF position.
6. Turn the water and air valves to the CLOSED position.

***
</details>

# Tips
BE VERY CAREFUL NOT TO DROP ANYTHING IN THE TANK. It is as deep as it looks, so it is not fun to fish for a lost part, clamp, etc.

FlowCUT will generate an estimated cut time. Even if everything goes perfectly and you don't need to stop the machine, it can be inaccurate over a long period of time. It estimated 76:48 for a cut that took about 100 minutes (uninterrupted).

I guess be careful that FlowPATH doesn't randomly distort your part since it seems that happened once (while using a linear pattern to cut 4). Not sure what happened to distort the part.

If your XY home is above no material or only a small amount of material, it may be easier to set your Z home elsewhere. To do this, raise the Z in LOW JOG MODE and then move the XY position to a comfortable location to zero, ideally close to the computer so one hand can push `pg up` and the other can validate the position. Find your Z home. Now, in FlowCUT, click the `Z` tab at the bottom of the screen. Write down the yellow number in black text. This is your absolute Z position. Raise the Z and return to your XY user home. Lower until the Z reading in FlowCUT matches the number you wrote down.

I recommend setting the Z-axis a little higher than the material's thickness. Here's why: if it's too low, you may scrape across your material, dislodging it and ruining your part. When it tries to cut, it may be too close, which could cause a clog of abrasive. Fixing this will necessitate disassembling much of the tool head and blowing the abrasive tube out. Meanwhile, being too cautious and too high might be too weak to cut through, which means you will have to cut again. But that has never happened to me, whereas the former situation of the tool head being too low and the material warping during the cut and then catching the tool head has happened to me twice.

