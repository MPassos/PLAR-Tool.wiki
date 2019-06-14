TBD.

PLAR-tool uses [trivial graph format (*.tgf)](https://en.wikipedia.org/wiki/Trivial_Graph_Format) as input:
```java
1 class_A  //class A
2 class_B  //class B
#
1 2  //class_A calls class_B
```

To extract PLAR-input in automated way, we suggest the use of [Stan4J tool.](http://stan4j.com):
- Installing Stan4J as Eclipse plugin, or
- Download standalone version of Stan4j

For more information about dependency analysis using Stan4J, check the following [link.](http://stan4j.com/dean/)

Extracting the variants structural information using Stan4J

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_01.png" width="250">

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_02_1.png" width="250">

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_02_2.png" width="250">