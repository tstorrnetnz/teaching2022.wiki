[How to think like a computer scientist (HTTLACS) ](https://drive.google.com/file/d/0BzdQz45DMVPtSzFjLWw2R012UWs/view)

[Otago Workbook L2](https://drive.google.com/file/d/0BzdQz45DMVPtYlZQOVlOY3Mxc0E/view?usp=sharing&resourcekey=0-gSIZKsR3X_iBe-eFkVS5fA)

[Otago Workbook L3](https://drive.google.com/file/d/0BzdQz45DMVPtaUlpR29RZVpOcG8/view?resourcekey=0-uaABOuCDLnuBy0amQ70UKQ)



## Learning Aims - understand and use Arrays and Arraylists

This covers what we loosely call collections. In Level 2 you may have been familiar with lists, for example a list of names. Java has multiple ways of doing this that can be chosen depending upon their use.
The reading/ relevant parts in our resources are:
* Chapter 7 of the Y12 Otago uni Level 2 book - Arrays
* Chapter 3 of the Y13 Otago uni Level 3 book - Array lists
* [Chapter 7](https://books.trinket.io/thinkjava2/chapter7.html) of the How to think like a computer scientist book - Arrays
* Sections [13.9](https://books.trinket.io/thinkjava2/chapter13.html#item781), [14.1](https://books.trinket.io/thinkjava2/chapter14.html#item800) for Array lists

**Key ideas:**

Arrays, Arraylists and Hashmaps are ways we can organise collections of data in Java.
* _Arrays_ are a 'list' where you have a fixed number of places in the list, determined when you create the list. For example a list of days in the week always has 7 _elements_ (spaces/places). Arrays generally are made to hold one type of data, e.g. String or int, NOT String and int.
* _Arraylists_ are very similar to arrays except you can add or delete elements  - it can grow or reduce in size - once it has been created.  Arraylists generally are made to hold one type of data, e.g. String or int, NOT String and int.For example, an arraylist of names of students attending a school would work as the number changes over time.
* _Hashmaps_ are lists that have a key:value structure e.g. NSN:Student Name and are optimised so that you can search them quickly by the key to find the value.


Videos made by me that outline these ideas include:
* [Introduction to indexed data structures](https://youtu.be/2am_YXg2j2M)
* [Array Methods](https://youtu.be/vI9IOKB8NLs)
* [Arraylist methods](https://www.youtube.com/watch?v=UConvg8czS4)

Some repls that I use for teaching
* Arrays: https://repl.it/@trevorstorr/Java-Arrays
* Arraylists: https://repl.it/@trevorstorr/Java-ArrayLists

### For you to do:

Work through the above resources as you feel the need (Reading/videos/repls) and the do the following problems:
* 070 https://replit.com/@trevorstorr/202170#Main.java
* 074 https://replit.com/@trevorstorr/202174#Main.java
* 081 https://replit.com/@trevorstorr/2021081#Main.java
* 103 https://replit.com/@trevorstorr/2021103#Main.java
* 104 https://replit.com/@trevorstorr/2021104#Main.java
* 105 https://replit.com/@trevorstorr/2021105#Main.java
* 106 https://replit.com/@trevorstorr/2021106#Main.java
* 107 https://replit.com/@trevorstorr/2021107#Main.java
* 110 https://replit.com/@trevorstorr/2021110#Main.java

**Extra work for the enthusiastic**

**Hashmaps**

Hashmaps are a type of data structure that allows you to store information as a pair. For example name:address or NSN number: Name

It is much simpler to use hashmaps for data that naturally occurs in pairs than an array or arraylist.

There are special methods for inserting, deleting and searching hashmaps, and also specialised types of hashmaps.

[This video introduces the concept of hashmaps ](https://www.youtube.com/watch?v=MfhjkfocRR0&t=17s) - sometimes called hash tables (the last part on linking is not required at this level)
[This page has a really simple introduction](https://www.guru99.com/working-with-hashmaps.html) to hashmaps in Java. 

And [here is a more detailed page](https://beginnersbook.com/2013/12/hashmap-in-java-with-example/) that has an example and documentation on how to use hashmaps.

I have made a simple repl that demonstrates this for NSN numbers and student names. https://repl.it/@trevorstorr/Hashmap-example

**Task** - copy my repl into one of your own. Use the iterator in the “more detailed page” example to find the value “Trevor Storr” and get the NSN number for that entry - ie find the key for a value.
