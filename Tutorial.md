Following, we describe how to use the PLAR-tool in a simple 3-step-way: 

1. To extract PLAR-input in automated way, we suggest the installation and use of [Stan4J.](http://stan4j.com):
- [Installing Stan4J as Eclipse plugin](http://stan4j.com/download/ide/), or
- [Download standalone version of Stan4j](http://stan4j.com/download/app/)

Additional information:
- We also performed empirical studies with [Analizo](http://analizo.org/) and [Understand](https://scitools.com). We will publish the findings soon.
- The tool support usage in this step is not mandatory. To perform manual description or develop converters use the following input format. PLAR-tool uses [trivial graph format (*.tgf)](https://en.wikipedia.org/wiki/Trivial_Graph_Format):
```java
1 class_A  //class A
2 class_B  //class B
#
1 2  //class_A calls class_B
```

2. Exporting the variants structural information extracted with Stan4J.
- Follow the steps described in [this guideline](stan4j).
- For more information about dependency analysis using Stan4J, check the following [link.](http://stan4j.com/dean/)

3. Running the PLAR-tool
- Download the [PLAR-tool latest version.](https://github.com/MPassos/PLAR-Tool/releases)
- Follow the steps described in [this guideline](plar-tool)

## For more information
This tutorial was helpful to you somehow? How can we improve it and provide information that you need? Please send your comments and suggestions to [Crescencio Lima](mailto:crescencio@gmail.com). 