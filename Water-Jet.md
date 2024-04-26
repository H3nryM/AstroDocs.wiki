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

# Prerequisites
You must be Ware Lab machine shop certified (preferably Hurco too). Then, you may be trained and approved to use the water jet.

Once you are given access to the FLOW water jet, refer to this page to help remember how to use it.

Also, there is a [training manual by other Ware Lab teams](https://docs.google.com/document/d/1pr9Ws_DVR7j11u15VdsV0Mt4YE1oI73gxyzDyBHe6Bo/edit?usp=drive_link) that this page expands upon.

# Before you go
## Booking time
The water jet, currently, is subject to reservations shown on [this calendar](https://outlook.office365.com/calendar/published/e269c2b152cc4793a4a2d3c7a3c707a4@vt.edu/0423b449bd51496cb0b83fcbb9ce54ea9872188882869202095/calendar.html).

To make a reservation, email the AEDL manager, [Bob Schoner](https://www.aoe.vt.edu/people/staff/bob-schoner.html) (bschoner56@vt.edu) with the Ware Lab manager [Dewey Spangler](https://eng.vt.edu/about/biographies/dewey-spangler.html) (spangler@vt.edu) and Ware Lab assistant manager [Phillip Ratcliff](https://eng.vt.edu/about/biographies/phillip-ratcliff.html) (pratclif@vt.edu) cc'd. The email should just be a day and time window that is available on [the calendar](https://outlook.office365.com/calendar/published/e269c2b152cc4793a4a2d3c7a3c707a4@vt.edu/0423b449bd51496cb0b83fcbb9ce54ea9872188882869202095/calendar.html).

## Stuff to bring
- Your water jet badge
- Safety glasses
- Material to cut
- Flash drive with DXFs **know the units that it was exported in**

# Setup
First, sign in on the sign-in sheet.

## Machine setup

To power on the machine, reference [the aforementioned training manual by other Ware Lab teams](https://docs.google.com/document/d/1pr9Ws_DVR7j11u15VdsV0Mt4YE1oI73gxyzDyBHe6Bo/edit?usp=drive_link) **BUT DO NOT DO STEP 6.** Also, a new water valve was added at the bottom. The air valve to the machine is on the right.

<details>
  <summary>Reproduced steps without pictures</summary>

1. Raise the (upper left) switch to the ON position.
2. Raise the (lower left) switch to the ON position.
3. Turn the (upper right) switch to the ON position. Please turn it carefully because it is already breaking from students turning it past the ON position.
4. Turn the switch on the back of the water jet to the ON position.
5. Turn the water and air valves to the OPEN position.
</details>

Go to the computer. Make sure that all three green buttons are illuminated. If the "driver power" one is not illuminated, push it once. Confirm that no red emergency stop buttons are depressed.

## Abrasive setup
Look into the abrasive hopper to see how much material is in it. If you need more, [load the abrasive hopper](#load-the-abrasive). If not, [seal the abrasive hopper](#seal-the-hopper).

### Load the abrasive
First, note that you are using a bag of garnet on the sign-in sheet.

If the hopper is sealed, turn the air valve to depressurize it. Hold the lid by its handle so it doesn't fall.

Pour a bag of garnet into the hopper. They are currently in a pile in the corner. Since they are 55 lbs each, you could put one on the rolling chair to help you. **If you overfill the hopper, you will have a bad time.** Be careful to fill it with enough room to seal it.

Brush any excess garnet from the top into the hopper.

### Seal the hopper
Lift the lid by its handle. Shake or brush any remaining garnet off of it, otherwise you will not get a good seal.

With the lid centered at the top, turn the air valve back on to pressurize the hopper.

## FlowPATH
At the computer, plug in your flash drive with your DXF files. Ideally, they should have the units that they were exported in their file name.

Launch FlowPATH.

<details>
  <summary>Changing units</summary>

Since the machine operates in imperial units (i.e. inches), if your DXF was exported in SI units (i.e. centimeters), you will need to convert them.

Before you open the DXF file, select the right system of units (Imperial or SI) by choosing "Inch" or "Millimeter" and then open the DXF. For example, if  your DXF was exported in centimeters, select "Millimeter".
</details>

Open your DXF using `File -> Open`.

Move your DXF onto the grid. This represents the water jet's bed, where the bottom left corner will be your user-defined home position. Therefore, it would be a good idea to keep your part near this point so you will have an easy time finding a home position, but give a small amount of room because the path will automatically generate a lead-in.
 

## FlowCUT


# Cutting
Put on the required PPE:
- Eye protection
- Hearing protection
- Gloves
- Respirator (if cutting composites)

# Postprocessing
Use the hose to wash the abrasive material right off.

Then, deburr edges with a deburring tool.

# Shutting down
Reverse the [Setup](#Setup) steps.

# Tips
> Note: FlowCUT will generate an estimated cut time. Even if everything goes perfectly and you don't need to stop the machine, it can be inaccurate over a long period of time. It estimated 76:48 for a cut that took about 100 minutes uninterrupted.

I guess be careful that FlowPATH doesn't randomly distort your part since it seems that happened.
