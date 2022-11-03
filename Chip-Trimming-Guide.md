**Chip Trimming Guide**

The following guide will cover every step of the chip trimming process as best as possible, while also going over the various caveats, complications and best practices. It will also go over the best workflow and order of operations.
While any chip with a leadframe can be trimmed in roughly the same manner/using the same steps, this guide is specifically geared towards NES chips in particular which are DIP40.

# **DISCLAIMER**
Trimming the chips required for TinyTendo is a risky, delicate and tedious process, and can result in irreparable damage to your hardware (chips), and due to the use of power tools, injury could occur if not done properly.
I am not responsible for any damage at all done to you or your hardware, follow this guide at your own risk.
 

# **REQUIREMENTS**
* Eye, and lung protection
* Rotary Tool (Dremel)
* Diamond rotary tool cutting wheel
* Rotary tool sanding drum bit, with fine grit sandpaper (600 grit at least is preferable)
* Calipers (Preferably digital)
* Sharp marking tool (An exacto/craft knife was used in this guide)
* Straight edge (can be a ruler)




# GUIDE:


## **STEP 1:**

In order to trim the chips, the first step is to remove the leads, this is done by first cutting the majority of them off with a rotary tool cutting wheel, and then filing the remainder off until they are flush with the edge of the package.

![Cutting Leads](https://i.imgur.com/VQ78ThUl.jpg) ![Filing Leads](https://i.imgur.com/CRzGyxnl.jpg) ![Finished Leads](https://i.imgur.com/dJuzrnSl.jpg)



When Finished with this step, the chip should look like this:


![Chip with Trimmed Leads](https://i.imgur.com/ott6LrUl.jpg)

Optionally, to reduce the time required to complete the next step you can cut 18.75mm off of each end of the chip.
This will result in something looking like this:

![Marking Cut Line](https://i.imgur.com/R2fBgKRm.jpg)
![Cutting Excess](https://i.imgur.com/t0ImLSSm.jpg)
![Cut Chip](https://i.imgur.com/reGC3Xgm.jpg)


## **STEP 2:**
The next step is the the most time consuming part, and requires a great deal of care to do properly.
The package of the chip must be ground away from the bottom to expose the leadframe and die. This is done using a rotary tool sanding drum.

While grinding away the package, the first internal feature you will encounter is the die pad, this is what the silicon die is attached to within the chip. When you reach this pad, it is recommended to focus your attention to sanding the surrounding areas to expose the leadframe, and remove the die pad after the rest is exposed. This helps prevent damage to the die.


The die pad will look like this:


![Die Pad](https://i.imgur.com/vOlS8MXl.jpg)


(*The die pad is removed in the following photo, but should not be removed yet for you, it was removed due to the way the chip was prepared for the guide photos*)

 
![Sanding the Chip](https://i.imgur.com/hxSIMGfl.jpg)

The result should look like this: 

![Ground Chip](https://i.imgur.com/0HOCZJpl.jpg)



## **STEP 3:**

The 3rd and final step is to cut the now ground down chip down to size, this is perhaps the easiest step to mess up and the most complex so it needs quite a bit of explanation.
Firstly there are complications in measuring/marking the cut line for trimming the chip.

The first complication is that due to manufacturing inaccuracies the external dimensions of the chip can vary by as much as +/- 0.3mm in any or all of the 3 dimensions, this means you cannot mark the cut line from the external dimensions.
Additionally, the silicon die can also vary in placement within the chip by some amount in any of the 3 dimensions, this means you cannot mark the cut line by referencing the die.

The only method of measuring/marking the cut line is by referencing the leadframe ends, or more specifically the opening in the leadframe.
This is why we ground the chip before cutting, as we cannot cut the chip without being able to see the leadframe.
The dimensions of the leadframe opening on your chip may be different than the chip shown, but the measurements for my chip are shown below:


![Measurement Diagram 1](https://i.imgur.com/5uE1kLi.png)
![Measurement Diagram 2](https://i.imgur.com/GCzip7L.png)