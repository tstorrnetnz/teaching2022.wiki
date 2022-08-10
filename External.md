#  Introduction
The external (quick reminder 3 credits), is a DCAT (digital test at school and held in 2 months time.). My experience is that students can do this very successfully. The topic we are doing is **Formal Languages**. The external that you do about your project is very straightforward - I will cover this in just one lesson before the end of term.

## Assessment dates

Mt Hutt College Weds 26 Oct T4W2

Marian College Thursday 27 Oct T4 W2

Christchurch Adventist School Thursday 20 Oct T4W1

Dunstan High School Monday 19 September T3W9


# Formal Languages

There are 3 areas to this and 2 main resources.

The 3 Areas:

**Finite State Automata**  Resource chapters [15.1](https://www.csfieldguide.org.nz/en/chapters/formal-languages/whats-the-big-picture/), [15.2](https://www.csfieldguide.org.nz/en/chapters/formal-languages/getting-started/) and [15.3](https://www.csfieldguide.org.nz/en/chapters/formal-languages/finite-state-automata/) of the Computer Science Field Guide.

**Regular Expressions** Resource chapter [15.4](https://www.csfieldguide.org.nz/en/chapters/formal-languages/regular-expressions/) of the Computer Science Field Guide

**Context Free Grammars** [this google document](https://drive.google.com/file/d/1FB8wa1XgqKcuttP406ZuMijwsMpUUIKm/view)

We will work through each of the areas separately.

 You will need to read/do all the activities in each of the sections above, as well as the activities in class.

## Finite State Automata

[Short video series](https://www.youtube.com/playlist?list=PL6A42PgbxHNQA4p1SdZYv2a9ByWIBB2KJ) (watch in your own time about 15 minutes total)

We will/you need to work through the exercises in chapters [15.1](https://www.csfieldguide.org.nz/en/chapters/formal-languages/whats-the-big-picture/), [15.2](https://www.csfieldguide.org.nz/en/chapters/formal-languages/getting-started/) and [15.3](https://www.csfieldguide.org.nz/en/chapters/formal-languages/finite-state-automata/) of the Computer Science Field Guide.


Exorcisor is available on the internet archive  https://web.archive.org/web/20161206072501/http://www.swisseduc.ch/compscience/exorciser/download.html

After doing these exercises, you should be able able to understand how FSA’s work and what they are used to represent including:
Accepting state
Transitions
Valid string
Advantages/disadvantages of FSA’s

## Regular Expressions

Here is the required reading and exercises

https://www.csfieldguide.org.nz/en/chapters/formal-languages/regular-expressions/

Key points:

* Regular expressions are used for matching Strings (text/numbers) and are very powerful.
* Most programming languages have the ability to use regular expressions
* Regular expressions and Finite state automata are interchangeable - every FSA can be made into a RE (and vice versa)
* You need to be able to make and read simple regular expressions
* The challenges at Designing Regular Expressions in the above link are good challenges to test yourself (see below)

### Exercises
Here are some ideas for regular expressions for you to try to create. You can check them using the[ Regular Expression Searcher](https://www.csfieldguide.org.nz/en/interactives/regular-expression-search/?reference=true) as we did earlier, but you'll need to make up your own text to check your regular expression. When testing your expressions, make sure that they not only accept correct strings, but reject ones that don't match, even if there's just one character missing.
You may find it easier to have one test match string per line in the test area. You can force your regular expression to match a whole line by putting "^" (start of line) before the regular expression, and "$" (end of line) after it. For example, "^a+$" only matches lines that have nothing but "a"s on them.
Here are some challenges to try to create regular expressions for:
* local forms of non-personalised number plates (e.g. AB1234 or ABC123 in New Zealand)
* any extended form of the word "hello", e.g. "helloooooooooooo"
* variants of "aaaarrrrrgggggghhhh"
* a 24-hour clock time (e.g. 23:00) or a 12-hour time (e.g. 11:55 pm)
* a bank account or credit card number
* a credit card expiry date (must have 4 digits e.g 01/15)
* a password that must contain at least 2 digits (don't test it against your own!)
* a date
* a phone number (choose your format e.g. mobile only, national numbers, or international)
* a dollar amount typed into a banking website, which should accept various formats like "1.43", "1", "21.43", and ",000", but not "21$", "21.5", "5,0000.00", and "300$".
* acceptable identifiers in your programming language (usually something like a letter followed by a combination of letters, digits and some punctuation symbols)
* an integer in your programming language (allow for + and - at the front, and some languages allow suffixes like L, or prefixes like 0x)
* an IP address (e.g. 172.16.5.2 or 172.168.10.10:8080)
* a MAC address for a device (e.g. e1:ce:8f:2a:0a:ba)
* postal codes for several countries e.g. NZ: 8041, Canada: T2N 1N4, US: 90210
* a (limited) http URL, such as "http://abc.xyz", "http://abc.xyz#conclusion", "http://abc.xyz?search=fgh".

## Context Free Grammars

The third and final ‘new’ thing for the external is something called Context Free Grammars. [The main resource for CFG’s is this pdf](https://drive.google.com/file/d/1Xv1O2M1P7wnsk4nAYdSCeKn3tc4pKpV0/view?usp=sharing). Feel free to download and save.

The notes below are just a quick summary of the pdf above - please work through it!

You will need to watch [this video](https://www.dropbox.com/s/5lxfqzxwae3at6l/CSFG%20explanation%20of%20grammar%20challenge.mp4?dl=0) that demonstrates the ‘test’ system we will use.

**Key term:** Each rule is called a production.

* Here is the [live interactive](https://csfieldguide.org.nz/en/interactives/cfg-equation-builder/?productions=S:%27a%27%20S%20%27a%27%20%7C%20%27b%27&examples=b%7Caba%7Caabaa%7Caaabaaa&hide-generator=true) that you can use to show that you understand CFG’s
* And [another slight different grammar](https://csfieldguide.org.nz/en/interactives/cfg-equation-builder/?productions=S:%27a%27%20S%20%27b%27%7C%27ab%27&examples=ab%7Caabb%7Caaaabbbb%7Caaaaaabbbbbb&hide-generator=true) for you to try out
* [Here is one](https://csfieldguide.org.nz/en/interactives/cfg-equation-builder/?productions=S:S%20S%20%7C%20%27a%27%20S%20%27b%27%7C%27ab%27&examples=ab%7Cabab%7Caabbaabb%7Cababab%7Cababaaaabbbb%7Caaaabbbbabaaabbbab&hide-generator=true) that is slightly more challenging
* Syntax errors are when you have typed something in a programming language that breaks a rule/production of the Context Free Grammar for that programming language.

CFG’s can also be used to make mathematical expressions
[Video - explaining this is here](https://www.dropbox.com/s/j655e03z1ch5lvr/Expression%20grammar%20demonstration.mp4?dl=0)

### Excercises
* [Some for you to try out are here](https://csfieldguide.org.nz/en/interactives/cfg-equation-builder/#)
