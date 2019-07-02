# Running the PLAR tool
We organized the guideline in these following steps:
- [Comparing two variants](#comparing-two-variants);
- [Comparing more than two variants](#comparing-more-than-two-variants);
- [Describing PLAR tool outputs](#describing-PLAR-tool-outputs).


## Comparing two variants
**Pre-conditions:** Perform steps 1 and 2 of the [tutorial](tutorial). Extract at least two graphs for two different variants.

1. Execute the [PLAR-tool executable](https://github.com/MPassos/PLAR-Tool/releases). By default the PLAR-tool opens in the option to merge two variants.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_05.png" width="450">

2. Select Product 1 **Choose...** button to define the first variant.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_05_1.png" width="450">

3. Browser to the folder with the extracted files. Select the extracted *.tgf file for variant 1. Click on the **Open** button:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_06.png" width="450">

4. Select Product 2 **Choose...** button to define the second variant.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_05_2.png" width="450">

5. Browser to the folder with the extracted files. Select the extracted *.tgf file for variant 2. Click on the **Open** button.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_06.png" width="450">

6. After defining the two variants, click on the **Merge Products** button.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_06_1.png" width="450">

7. **Expected Result:** Design Structure Matrix (DSM), Metrics Report, Nodes and Dependencies Report, Graph (with variability representation), and UML class diagram.


## Comparing more than two variants
**Pre-conditions:** Perform steps 1 and 2 of the [tutorial](tutorial). Extract more than two graphs for different variants.

1. Execute the [PLAR-tool executable](https://github.com/MPassos/PLAR-Tool/releases). By default the PLAR-tool opens in the option to merge two variants.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_05.png" width="450">

2. Select the **PLA Recovery** option:

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_05_3.png" width="450">

3. Select the **Choose Folder** to define the folder with the extracted files.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_07.png" width="450">

4. Browser to the folder with the extracted files. Select the extracted *.tgf files. Click on the **Open** button.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_06.png" width="450">

5. Select the **Merge** button.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_07_1.png" width="450">

6. **Expected Result:** Design Structure Matrix (DSM), Metrics Report, Nodes and Dependencies Report, Product Line Architecture (with variability representation), and UML class diagram.

## Describing PLAR tool outputs
The PLAR-tool output index.html summarises the tool's output.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_1.png" width="320">

The PLAR-tool outputs are organized as follows:
- [Design Structure Matrix (DSM)](#dsm);
- [Metrics Report](#metrics-report);
- [Nodes and Dependencies Report](#nodes-and-dependencies-report);
- [Product Line Architecture (PLA)](#pla);
- [UML class diagram](#uml-class-diagram).

### DSM
TBD.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_4.png" width="450">


### Metrics Report
TBD.

```java
COMPONENT METRICS

SSC:0.6

SVC:0.4

COMMON COMPONENTS TOTAL:9

VARIABILITY COMPONENTS TOTAL:6

RELATION METRICS

RSSC:0.41025642

RSVC:0.5897436

COMMON RELATIONS TOTAL:16

VARIABILITY RELATIONS TOTAL:23

CRR FOR EACH COMPONENT

CycleWorkSpace CRR:38.064514

Edge CRR:80.645164

EdgeIfc CRR:100.0

EdgeIter CRR:100.0

FinishTimeWorkSpace CRR:46.451614

GlobalVarsWrapper CRR:15.483871

Graph CRR:100.0

Main CRR:100.0

Neighbor CRR:100.0

NeighborIfc CRR:100.0

NumberWorkSpace CRR:61.935486

Vertex CRR:100.0

VertexIter CRR:100.0

WorkSpace CRR:100.0

WorkSpaceTranspose CRR:46.451614

CRR FOR EACH RELATION

CycleWorkSpace Vertex CRR:38.064514

CycleWorkSpace WorkSpace CRR:38.064514

Edge EdgeIfc CRR:80.645164

Edge Neighbor CRR:61.290325

Edge Vertex CRR:80.645164

EdgeIfc Vertex CRR:100.0

EdgeIter EdgeIfc CRR:100.0

FinishTimeWorkSpace Vertex CRR:46.451614

FinishTimeWorkSpace WorkSpace CRR:46.451614

Graph Edge CRR:61.290325

Graph EdgeIfc CRR:100.0

Graph EdgeIter CRR:61.290325

Graph Neighbor CRR:100.0

Graph NumberWorkSpace CRR:61.935486

Graph Vertex CRR:100.0

Graph VertexIter CRR:100.0

Graph WorkSpace CRR:100.0

Graph FinishTimeWorkSpace CRR:46.451614

Graph WorkSpaceTranspose CRR:46.451614

Graph CycleWorkSpace CRR:38.064514

Main Graph CRR:100.0

Main Vertex CRR:100.0

Main VertexIter CRR:100.0

Neighbor Edge CRR:61.290325

Neighbor Vertex CRR:100.0

Neighbor EdgeIfc CRR:38.709675

Neighbor NeighborIfc CRR:38.709675

NumberWorkSpace Vertex CRR:61.935486

NumberWorkSpace WorkSpace CRR:61.935486

Vertex EdgeIfc CRR:61.290325

Vertex EdgeIter CRR:61.290325

Vertex GlobalVarsWrapper CRR:15.483871

Vertex Neighbor CRR:100.0

Vertex VertexIter CRR:100.0

Vertex WorkSpace CRR:100.0

VertexIter Vertex CRR:100.0

WorkSpace Vertex CRR:100.0

WorkSpaceTranspose Vertex CRR:46.451614

WorkSpaceTranspose WorkSpace CRR:46.451614
```

...

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_6.png" width="460">

...

### Nodes and Dependencies Report
TBD.

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_7.png" width="450">

...

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_8.png" width="460">

...

### PLA
TBD.

```java
digraph G {
    size= "15,15";
    rotate = 180;
    "CycleWorkSpace"[label="CycleWorkSpace",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "Edge"[label="Edge",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "EdgeIfc"[label="EdgeIfc",shape=ellipse,color=blue,fontcolor=black,style=""];
    "EdgeIter"[label="EdgeIter",shape=ellipse,color=blue,fontcolor=black,style=""];
    "FinishTimeWorkSpace"[label="FinishTimeWorkSpace",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "GlobalVarsWrapper"[label="GlobalVarsWrapper",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "Graph"[label="Graph",shape=ellipse,color=blue,fontcolor=black,style=""];
    "Main"[label="Main",shape=ellipse,color=blue,fontcolor=black,style=""];
    "Neighbor"[label="Neighbor",shape=ellipse,color=blue,fontcolor=black,style=""];
    "NeighborIfc"[label="NeighborIfc",shape=ellipse,color=blue,fontcolor=black,style=""];
    "NumberWorkSpace"[label="NumberWorkSpace",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "Vertex"[label="Vertex",shape=ellipse,color=blue,fontcolor=black,style=""];
    "VertexIter"[label="VertexIter",shape=ellipse,color=blue,fontcolor=black,style=""];
    "WorkSpace"[label="WorkSpace",shape=ellipse,color=blue,fontcolor=black,style=""];
    "WorkSpaceTranspose"[label="WorkSpaceTranspose",shape=ellipse, color="#FF000055", style = dotted,fontcolor=black];
    "CycleWorkSpace" -> "Vertex" [color="#FF000055", font=6];
    "CycleWorkSpace" -> "WorkSpace" [color="#FF000055", font=6];
    "Edge" -> "EdgeIfc" [color="#FF000055", font=6];
    "Edge" -> "Neighbor" [color="#FF000055", font=6];
    "Edge" -> "Vertex" [color="#FF000055", font=6];
    "EdgeIfc" -> "Vertex" [color=blue,font=6];
    "EdgeIter" -> "EdgeIfc" [color=blue,font=6];
    "FinishTimeWorkSpace" -> "Vertex" [color="#FF000055", font=6];
    "FinishTimeWorkSpace" -> "WorkSpace" [color="#FF000055", font=6];
    "Graph" -> "Edge" [color="#FF000055", font=6];
    "Graph" -> "EdgeIfc" [color=blue,font=6];
    "Graph" -> "EdgeIter" [color="#FF000055", font=6];
    "Graph" -> "Neighbor" [color=blue,font=6];
    "Graph" -> "NumberWorkSpace" [color="#FF000055", font=6];
    "Graph" -> "Vertex" [color=blue,font=6];
    "Graph" -> "VertexIter" [color=blue,font=6];
    "Graph" -> "WorkSpace" [color=blue,font=6];
    "Graph" -> "FinishTimeWorkSpace" [color="#FF000055", font=6];
    "Graph" -> "WorkSpaceTranspose" [color="#FF000055", font=6];
    "Graph" -> "CycleWorkSpace" [color="#FF000055", font=6];
    "Main" -> "Graph" [color=blue,font=6];
    "Main" -> "Vertex" [color=blue,font=6];
    "Main" -> "VertexIter" [color=blue,font=6];
    "Neighbor" -> "Edge" [color="#FF000055", font=6];
    "Neighbor" -> "Vertex" [color=blue,font=6];
    "Neighbor" -> "EdgeIfc" [color="#FF000055", font=6];
    "Neighbor" -> "NeighborIfc" [color="#FF000055", font=6];
    "NumberWorkSpace" -> "Vertex" [color="#FF000055", font=6];
    "NumberWorkSpace" -> "WorkSpace" [color="#FF000055", font=6];
    "Vertex" -> "EdgeIfc" [color="#FF000055", font=6];
    "Vertex" -> "EdgeIter" [color="#FF000055", font=6];
    "Vertex" -> "GlobalVarsWrapper" [color="#FF000055", font=6];
    "Vertex" -> "Neighbor" [color=blue,font=6];
    "Vertex" -> "VertexIter" [color=blue,font=6];
    "Vertex" -> "WorkSpace" [color=blue,font=6];
    "VertexIter" -> "Vertex" [color=blue,font=6];
    "WorkSpace" -> "Vertex" [color=blue,font=6];
    "WorkSpaceTranspose" -> "Vertex" [color="#FF000055", font=6];
    "WorkSpaceTranspose" -> "WorkSpace" [color="#FF000055", font=6];
    subgraph cluster_0{
        label = "Variability";
        "CycleWorkSpace"
        "Edge"
        "FinishTimeWorkSpace"
        "GlobalVarsWrapper"
        "NumberWorkSpace"
        "WorkSpaceTranspose"
    }
    subgraph cluster_1{
        label = "Similarities" ;
        "EdgeIfc"
        "EdgeIter"
        "Graph"
        "Main"
        "Neighbor"
        "NeighborIfc"
        "Vertex"
        "VertexIter"
        "WorkSpace"
    }
}
```

Visual representation created using [graphviz](http://graphviz.org/)

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_2.png" width="850">

### UML class diagram
TBD.

```java
@startuml
    skinparam class{
        BackgroundColor <<Sim>> Blue
        ArrowColor <<Sim>> Blue
        BackgroundColor <<Var>> Red
        ArrowColor <<Var>> Red
    }
    package Variability <<Rect>>{
        class CycleWorkSpace <<Var>>
        class Edge <<Var>>
        class FinishTimeWorkSpace <<Var>>
        class GlobalVarsWrapper <<Var>>
        class NumberWorkSpace <<Var>>
        class WorkSpaceTranspose <<Var>>
    }
    package Similarities <<Rect>>{
        class EdgeIfc <<Sim>>
        class EdgeIter <<Sim>>
        class Graph <<Sim>>
        class Main <<Sim>>
        class Neighbor <<Sim>>
        class NeighborIfc <<Sim>>
        class Vertex <<Sim>>
        class VertexIter <<Sim>>
        class WorkSpace <<Sim>>
    }
    CycleWorkSpace --> Vertex
    CycleWorkSpace --> WorkSpace
    Edge --> EdgeIfc
    Edge --> Neighbor
    Edge --> Vertex
    EdgeIfc --> Vertex
    EdgeIter --> EdgeIfc
    FinishTimeWorkSpace --> Vertex
    FinishTimeWorkSpace --> WorkSpace
    Graph --> Edge
    Graph --> EdgeIfc
    Graph --> EdgeIter
    Graph --> Neighbor
    Graph --> NumberWorkSpace
    Graph --> Vertex
    Graph --> VertexIter
    Graph --> WorkSpace
    Graph --> FinishTimeWorkSpace
    Graph --> WorkSpaceTranspose
    Graph --> CycleWorkSpace
    Main --> Graph
    Main --> Vertex
    Main --> VertexIter
    Neighbor --> Edge
    Neighbor --> Vertex
    Neighbor --> EdgeIfc
    Neighbor --> NeighborIfc
    NumberWorkSpace --> Vertex
    NumberWorkSpace --> WorkSpace
    Vertex --> EdgeIfc
    Vertex --> EdgeIter
    Vertex --> GlobalVarsWrapper
    Vertex --> Neighbor
    Vertex --> VertexIter
    Vertex --> WorkSpace
    VertexIter --> Vertex
    WorkSpace --> Vertex
    WorkSpaceTranspose --> Vertex
    WorkSpaceTranspose --> WorkSpace
@enduml
```

Visual representation created using [PlantUML](http://plantuml.com/)

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Screen_Shot_08_3.png" width="850">

## For more information
Did these guidelines help you somehow? How can we improve it and provide information that you need? Please send your comments and suggestions to [Crescencio Lima](mailto:crescencio@gmail.com).