We create a simple example is to illustrate our PLA recovery approach. Next, we present two fictitious variants. Variant_1 was initially developed from scratch and then Variant_2 was developed by reusing the former variant using opportunistic reuse. The approach steps are presented in the following subsections.

- [Variant_1 source code analysis and extraction](#variant_1-source-code-analysis-and-extraction)
- [Variant_2 source code analysis and extraction](#variant_2-source-code-analysis-and-extraction)
- [Running the PLAR-tool](#running-the-plar-tool)


## Variant_1 source code analysis and extraction
We implemented a class called _Class_A_ that calls the method _foo()_ implemented by _Class_B}_.
```java
package package_X;

public class Class_A {
	private int test_1;
	
	public Class_A(Class_B B){
		test_1 = B.foo(); 
	}
}
```

Next, we implemented the _Class_B_ constructor and the method _foo()_. We grouped classes _Class_A_ and _Class_B_ in the _package_X_.
```java
package package_X;

public class Class_B {
	public Class_B(){}
	
	int foo(){
		return 0; 
	}
}
```

### Extracting the trivial graph (*.tgf) of Variant_1 with Stan4J
We extract the information in packages and classes. Follow the steps described in [this guideline](stan4j).

Next, we describe the *.tgf file with Variant_1 package information:
```java
1 package_X
#
```

Visual representation of the extracted package information:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Variant_1_packages.png" width="150">


Next, we describe the *.tgf file with Variant_1 class information:
```java
1 Class_A
2 Class_B
#
1 2 2
```

Visual representation of the extracted class information:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Variant_1_classes.png" width="180">


## Variant_2 source code analysis and extraction
Following, we present the Variant_2 source code. _Class_B_ constructor calls the _zoo()_ method implemented by _Class\_C_.

```java
package package_X;
import package_Y.*;

public class Class_B {
	private int test_2;
	public Class_B(Class_C C){
		test_2 = C.zoo(); 
	}
	
	int foo(){
		return 0; 
	}
}
```

Next, we describe Variant_2 implementation of _Class_C_. We organised the development project in two packages, _package_X_ and _package_Y_.

```java
package package_Y;

public class Class_C {
	public int zoo(){
		return 1; }
}
```

### Extracting the trivial graph (*.tgf) of Variant_2 with Stan4J
We extract the information in packages and classes. Follow the steps described in [this guideline](stan4j).

Next, we describe the *.tgf file with Variant_2 package information:
```java
1 package_X
2 package_Y
#
1 2 2
```

Visual representation of the extracted package information:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Variant_2_packages.png" width="150">

Next, we describe the *.tgf file with Variant_2 class information:
```java
1 Class_B
2 Class_C
#
1 2 1
```

Visual representation of the extracted class information:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Variant_2_classes.png" width="180">


## Running the PLAR-tool
Run the [PLAR-tool executable](https://github.com/MPassos/PLAR-Tool/releases). Follow the steps described in [this guideline](PLAR-tool). Following, we present the recovered information both in packages and classes analysis.

### Extracted PLA, packages analysis
The PLAR-tool outputs are organized as follows:
- [Design Structure Matrix (DSM)](#dsm-packages);
- [Metrics Report](#metrics-report-packages);
- [Nodes and Dependencies Report](#nodes-and-dependencies-report-packages);
- [Product Line Architecture (PLA)](#pla-packages);
- [UML class diagram](#uml-class-diagram-packages).

#### DSM packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/DSM_packages.png" width="150">

#### Metrics Report packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Metrics_packages.png" width="250">

#### Nodes and Dependencies Report packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Report_packages.png" width="350">

#### PLA packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/mergedgraph_packages.png" width="150">

#### UML class diagram packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/umlclassdiagram_packages.png" width="130">

### Extracted PLA, classes analysis
The PLAR-tool outputs are organized as follows:
- [Design Structure Matrix (DSM)](#dsm-classes);
- [Metrics Report](#metrics-report-classes);
- [Nodes and Dependencies Report](#nodes-and-dependencies-report-classes);
- [Product Line Architecture (PLA)](#pla-classes);
- [UML class diagram](#uml-class-diagram-classes).

#### DSM classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/DSM_classes.png" width="150">

#### Metrics Report classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Metrics_classes.png" width="250">

#### Nodes and Dependencies Report classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Report_classes.png" width="350">

#### PLA classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/mergedgraph_classes.png" width="250">

#### UML class diagram classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/umlclassdiagram_classes.png" width="230">