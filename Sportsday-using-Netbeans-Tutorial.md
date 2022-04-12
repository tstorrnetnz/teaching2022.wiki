[How to think like a computer scientist (HTTLACS) ](https://drive.google.com/file/d/0BzdQz45DMVPtSzFjLWw2R012UWs/view)

[Otago Workbook L2](https://drive.google.com/file/d/0BzdQz45DMVPtYlZQOVlOY3Mxc0E/view?usp=sharing&resourcekey=0-gSIZKsR3X_iBe-eFkVS5fA)

[Otago Workbook L3](https://drive.google.com/file/d/0BzdQz45DMVPtaUlpR29RZVpOcG8/view?resourcekey=0-uaABOuCDLnuBy0amQ70UKQ)

[Files for this project](https://drive.google.com/file/d/0BzdQz45DMVPtY2NPekJNd2h4elk/view?usp=sharing)

[Files for this project in Dr Java](https://drive.google.com/file/d/1mZEXHVWGFbbgvMo2WadTnoQC9_ZxcE4q/view?usp=sharing)

## Learning Aim: Be able to make a more complex GUI using Netbeans IDE

This programme is a good attempt at answering this problem:

>.. A programme to record results at a school sports day. It needs to be able to add events, add results and display the results…..

This sort of problem is something similar to an assessment type problem.  The answer/solution here is a very good grade.  It uses multiple classes, is robust and has arrays. The comments are helpful. The code has extensive comments (using a style that is good for your assessment).

The structure of the programme is summarised in the picture below.

![classes](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image33.rotated.jpg)

There are 3 Class files SportsDay, Event and SportsDayGUI.  The details are above.  Data is stored in an arraylist of events (in sportsday).  Each event has an arraylist of people for the results. Another way of looking at the overall design is shown in this diagram.

![classes2](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image9.rotated.jpg)

**MAKE SURE YOU UNDERSTAND ROUGHLY HOW THE PROGRAM WORK BEFORE PROCEEDING.** 

The programme will be able to add events, add results and then display them.

It would also have been very useful to incorporate using text files to store the data in (and read/write from/to).

You will need Netbeans open.  You should have done the Celcius converter Netbeans task beforehand. **THIS IS ESSENTIAL _ DO THIS NOW IF REQUIRED.**

## INSTRUCTIONS
1. Create a new project - lets call it SportsDay
1. Add a new JPanel form to the project and call it SportsDayGUI

Now lets try making the GUI

We are making a 3 tabbed layout.  This is made of a tabbed panel with 3 panes.

We will use the Swing containers Panel and Tabbed Pane to do this.

![img21](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image21.png)

Here’s the JPanel before any changes with Panel and Tabbed Pane visible in the top right.

![img24](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image24.png)

Drag a Tabbed pane into the JPanel and resize it so that it is larger - to about 800 by 600. This can be done by dragging or in the Jpanel Properties box

![img5](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image5.png)

Now drag a Panel (above the Tabbed Pane) into the GUI. Tab 1 should appear.

![img17](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image17.png)

![img44](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image44.png)

Select the tabbed pane by clicking in the area to the right of tab1. The properties box should say JTabbedPane1, NOT JPanel 1. Then drag another panel ...Tab 2, should appear.  Do the same for tab 3  **Save your work.**

***


We can now build the GUI further. Tab1 can be renamed by Right clicking on it > edit text. 

![img36](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image36.png)

Do the same for tabs 2 and 3.

![img41](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image41.png)

Now add: Jlabel, JButton, JCombobox and a ScrollPane (from the containers, top right).

![img7](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image7.png)

The ScrollPane needs it’s preferred size setting to 600, 800

![img43](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image43.png)

Drag a JText area into the scrollpane and set the dimensions to 164, 800.  A vertical scrollbar should appear.

![img16](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image16.png)

Now got to tab 2 - Add New Event. We need to add: labels. Comboboxes, Textfield and button (note yet to add the text field on the screenshot above).

![img2](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image2.png)

The age,gender and Time/Distance fields of the combobox can be set using the properties box, properties tab and clicking on the 3 dots to the right of the section called model (which should have item 1, item 2 etc in there.

![img6](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image6.png)

Change the values to:

U11
U12
U13
U14
U15
U16
U17
U18
U19

And click ok.

![img3](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image3.png)

Set the values for the gender combobox to Boys, Girls.

![img45](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image45.png)

...and the Time/Distance as well.

The writing in the Jtextfield should be removed - Right click on it > edit and delete it.

![img20](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image20.png)

The GUI should now look as above.  Save your work.

***

Let’s move on to Tab3 Add Event Results.

