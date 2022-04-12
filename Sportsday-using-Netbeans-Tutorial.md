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

![img13](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image13.png)

The top row is made of labels, a combobox and 2 jtextfields.  Remove the text from both textfields, and Item 1, Item 2 etc from the combobox using the same techniques as for tab 2.

![img30](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image30.png)

Add labels as above. We add extra labels for the time & distance variables and toggle the visibility depending on the type of event chosen.  This whole way of doing things required a lot of thinking through and was probably the most difficult part of the project.

![img12](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image12.png)

Now add JSpinners for the 3 fields. JSpinners are useful because it is easy to set min/max numbers on them - and they only accept Numbers.  This means that input validation (preventing unacceptable data being entered is easy and lets you get a better grade.  Hint - if you need a number as input JSpinners are great!) JSpinners can be found in the Swing Controls window.

![img29](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image29.png)

Don’t forget to add the save result button

**Save your work.**

***
We will now set the max and minimum in the Jspinners.

Here is the [documentation](https://www.google.com/url?q=https://docs.oracle.com/javase/7/docs/api/javax/swing/JSpinner.html&sa=D&source=editors&ust=1649730172180663&usg=AOvVaw1mcH9QJPpCAiv2y9J_60wB) for spinners - quite complicated.  Spinners can have several ‘models’ applied to them - dates, lists and numbers.  We need the number model. [Look at this example](https://docs.oracle.com/javase/tutorial/uiswing/components/spinner.html) - scroll down a little to see the three models.  The [numbermodel documentation](https://www.google.com/url?q=https://docs.oracle.com/javase/8/docs/api/javax/swing/SpinnerNumberModel.html&sa=D&source=editors&ust=1649730172181449&usg=AOvVaw1NdeV5VUmfvYeS4x8cBxCL) tells use that we can set min, max and intervals.

> A SpinnerModel for sequences of numbers. The upper and lower bounds of the sequence are defined by properties called minimum and maximum. The size of the increase or decrease computed by the nextValue and previousValue methods is defined by a property called stepSize. The minimum and maximum properties can be null to indicate that the sequence has no lower or upper limit. All of the properties in this class are defined in terms of two generic types: Number and Comparable, so that all Java numeric types may be accommodated. Internally, there's only support for values whose type is one of the primitive Number types:Double, Float, Long, Integer, Short, or Byte.

> To create a SpinnerNumberModel for the integer range zero to one hundred, with fifty as the initial value, one could write:

`Integer value = new Integer(50);`

`Integer min = new Integer(0);`

`Integer max = new Integer(100);`

`Integer step = new Integer(1);`

`SpinnerNumberModel model = new SpinnerNumberModel(value, min, max, step);`

`int fifty = model.getNumber().intValue();`

> Spinners for integers and doubles are common, so special constructors for these cases are provided. For example to create the model in the previous example, one could also write:

`SpinnerNumberModel model = new SpinnerNumberModel(50, 0, 100, 1);`

Lets think about this in terms of valid, reasonable inputs.

| | Spinner 1 | Spinner 2 | Spinner 3 |
| -------- | -------- | -------- | -------- |
| Time | Minutes 0 - 59 inclusive Interval of 1 (minute) | Seconds 0 - 59 inclusive Interval of 1 | Milliseconds 0 - 999 inclusive Interval of 1 |
| Distance | Metres 50 Interval of 1.This seems reasonable for a javelin throw - could set more though | Cm 99 - 100 would be a metre. Interval of 1 | Mm 9 - 10 would be a cm Interval of 1 |

Therefore the maximum and minimum will depend on if time or distance is selected. One way of controlling this is to have variables for the spinner max/min/interval and change the variables value when time/distance is selected. By pointing the Jspinners max/min/interval to the relevant variables we can make this work!

Add some variables to hold the min/max intervals. These go just after the variable that you can’t edit. Switch to source view. Just after the variables -the very end of your code, add a few extra lines inside the final } and add:

![img32](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image32.png)

Notice how the min is always 0, interval 1, value 0 and the max is not yet set.

To make the spinners get the values from these values we need to add some more code. This is done back in the GUI editor/design view.

![img22](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image22.png)

Select the first spinner and in the properties window for that spinner, choose the code tab. Select the 3 dots … to the right of the pre-creation code field.

![img40](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image40.png)

In the pop up window put:

`resultField1 = new SpinnerNumberModel(spinnerValue,spinnerMin,spinnerMax,spinnerInterval);`

(This is one line!)

![img19](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image19.png)

Next, right click on the spinner itself and select customize code.

![img34](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image34.png)

 Edit the parameter of the spinner so that it holds resultsField1. You will need select custom creation from the drop down on the left.

`jSpinner1 = new javax.swing.JSpinner(resultField1);`

![img23](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image23.png)

Finally change the spinner variable name from jSpinner1 to spinner1 in the code properties tab.  We do this so that the variable is named similarly to the BlueJ example.  **Complete all these changes for the other two spinners, spinner 2 and spinner 3.** Then add the resultsField1 2 and 3 to the variables.

`private     SpinnerNumberModel  resultField1;`

 `private     SpinnerNumberModel  resultField2;`

`private     SpinnerNumberModel  resultField3;`

![img10](https://github.com/tstorrnetnz/teaching2022/blob/main/sportsday%20tutorial%20images/image10.png)

The drop-down covers  resultField2 and 3.  The red exclamation mark shows an error. Left clicking on it gives the drop-down. The error is because we don’t have an import for javax.swing.SpinnerNumberModel. We can either add the import (click on it) or prepend (put before) the statement .ie.

`private     javax.swing.SpinnerNumberModel  resultField1;`

If you look in the auto-generated code you will see loads of the javax.swing….. This is another way of saying - get from  javax.swing…..

The import is easiest.

    `private     Integer     spinnerMax;

    private     Integer     spinnerMin = 0;

    private     Integer     spinnerInterval = 1;

    private     Integer     spinnerValue = 0;

    private     SpinnerNumberModel  resultField1;

    private     SpinnerNumberModel  resultField2;

    private     SpinnerNumberModel  resultField3;`

**Save your work!**

***
