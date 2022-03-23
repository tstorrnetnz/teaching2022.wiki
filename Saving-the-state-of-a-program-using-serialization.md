Code listings including whole project as a zip file, main.java and pen.java as separate files are at: https://drive.google.com/open?id=0BzdQz45DMVPtbzBnOE1GSVVCalE

***
You may find it useful to save the state of a program.

For example, you may have a program where you enter data, names etc and wish to save the program so that the data from a previous execution can be loaded when it is next run.  There are several ways to do this. One of them is serialization.

When a Java program is run, the data is stored in RAM. Serialization takes the data in RAM and saves it as a bytestream (binary) file. The bytestream file is not a txt file and can only be read by Java.

Serialization is an easy way to save and reload data. As most of your data will be stored in an arraylist(s) (especially if you are creating an arraylist of objects), the example below shows how to serialize data in an arraylist. It uses a modified version of the pens program (https://repl.it/Gl2A/19).  I did this using an editor called BlueJ. Repl would also work.  This program does not have a GUI - it’s easier to show this without the extra GUI code. Instead I made a simple text menu for saving.

Recap:  The pens program creates an arraylist of pen objects. It has 2 classes a Main Class and a Pen Class.  The pen objects are stored in an arraylist called pens.

I used 2 tutorials (both adapted) for this.  They are:

https://www.tutorialspoint.com/java/java_serialization.htm

http://beginnersbook.com/2013/12/how-to-serialize-arraylist-in-java/

## Overview:
Before using serialization, any classes that are involved need import java.io.*; and implements java.io.Serializable adding to the imports and class definitions
![import statement](https://drive.google.com/file/d/0BzdQz45DMVPtR0xIZ1V2ZW5iRW8/view?usp=sharing&resourcekey=0-My-1NF6SFQZVvl7kFLYjhA)
![import statement](https://drive.google.com/file/d/0BzdQz45DMVPtcjRNeWVRY2pCWVU/view?usp=sharing&resourcekey=0-ysrIYPXIxEpCIWTQDCGeXA)



