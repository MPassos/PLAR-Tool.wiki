# Extracted PLA, packages analysis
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
```java

digraph G {
    size= "3,3";
    rotate = 180;
    "Class_A"[label="Class_A", color="#FF0000",fontcolor=black];
    "Class_B"[label="Class_B",color=blue,fontcolor=black,style=""];
    "Class_C"[label="Class_C", color="#FF0000", fontcolor=black];
    "Class_A" -> "Class_B" [color="#FF0000", font=6];
    "Class_B" -> "Class_C" [color="#FF0000", font=6];
    subgraph cluster_0{
        label = "Variants";
        "Class_A"
        "Class_C"
    }
    subgraph cluster_1{
        label = "CORE" ;
        "Class_B"
    }
}
```

Visual representation
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/mergedgraph_packages.png" width="150">

#### UML class diagram packages
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/umlclassdiagram_packages.png" width="130">