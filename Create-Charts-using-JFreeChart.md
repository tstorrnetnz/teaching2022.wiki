It is easy to create line graphs and pie charts using [JFreeChart](https://www.jfree.org/jfreechart/) JFreeChart. This tutorial will get you started.

## Installation

1. Download the [zip file ](https://github.com/jfree/jfreechart/releases/tag/v1.5.2) and expand/extract it to a safe location on your computer.
1. It now needs adding to Netbeans. In Netbeans go to Tools -> Libraries
![dependencies](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2009-32-56.png)


1. Select ![new library](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2009-34-10.png)'New Library'
1. Change MyLibrary to JFreechart 1.5.3 and select OK
1. Use Add Jar/Folder to select the extracted folder of the zip file you downloaded.
1. **If your project is a Maven Project** - Right click on Dependencies in your project,  -> Add Dependency![dependency](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2009-49-20.png)

1. Complete the box as follows ![info](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2009-51-54.png)
## Using JFreechart

JFreechart is well documented with quite a few examples available for you to look at on the internet. I have made one example and produced this nice pie chart. ![pie chart](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2009-58-51.png) The code  for this [can be found here.](https://github.com/tstorrnetnz/teaching2022/tree/main/javafreechartexample). It uses two classes - a separate main class to run the GUI. It has a separate method to create a dataset and another method to create a chart. The constructor creates a dataset, a chart and a chartpanel. It then puts the chart in the chartpanel of a pane. The main method in the separate Main class controls/starts this process.

## Examples

There are plenty of different charts that you can make [have a look here, for example](https://www.jfree.org/jfreechart/samples.html) ![jfreechart](https://github.com/tstorrnetnz/teaching2022/blob/main/Screenshot%20from%202022-06-30%2010-28-38.png)

It should be straightforward to read data from a text file into an arraylist and then use the data in the arraylist for a chart. Youtube has planty of tutorials on using Jfreechart. The API documentation is [also available](https://www.jfree.org/jfreechart/javadoc/index.html). I suggest making a separate netbeans program to see how Jfreechart works with your sample data before using it in your real project.