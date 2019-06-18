# Extracted PLA, classes analysis

The PLAR-tool outputs are organized as follows:
- [Design Structure Matrix (DSM)](#dsm-classes);
- [Metrics Report](#metrics-report-classes);
- [Nodes and Dependencies Report](#nodes-and-dependencies-report-classes);
- [Product Line Architecture (PLA)](#pla-classes);
- [UML class diagram](#uml-class-diagram-classes).

#### DSM classes
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/DSM_classes.png" width="150">

#### Metrics Report classes
```java
COMPONENT METRICS
SSC: 0.33333334
SVC: 0.6666667
COMMON COMPONENTS TOTAL: 1
VARIABILITY COMPONENTS TOTAL: 2

RELATION METRICS
RSSC: 0.0
RSVC: 1.0
COMMON RELATIONS TOTAL: 0
VARIABILITY RELATIONS TOTAL: 2

CRR FOR EACH COMPONENT
Class_A CRR: 50.0
Class_B CRR: 100.0
Class_C CRR: 50.0

CRR FOR EACH RELATION
Class_A Class_B CRR: 50.0
Class_B Class_C CRR: 50.0
```
<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/Metrics_classes.png" width="250">

#### Nodes and Dependencies Report classes
```java
Nodes:
Class_A - Game_1 - appear(s) in 50% of the projects
Class_B - Game_1 Game_2 - appear(s) in 100% of the projects
Class_C - Game_2 - appear(s) in 50% of the projects

Dependencies:
Class_A Class_B - Game_1 - appear(s) in 50% of the projects
Class_B Class_C - Game_2 - appear(s) in 50% of the projects
```

#### PLA classes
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

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/mergedgraph_classes.png" width="250">

#### UML class diagram classes

```java
@startuml
    skinparam class{
        BackgroundColor <<Sim>> lightBlue
        ArrowColor <<Sim>> Blue
        BackgroundColor <<Var>> LightPink
        ArrowColor <<Var>> Red
    }
    package Variants <<Rect>>{
        class Class_A <<Var>>
        class Class_C <<Var>>
    }
    package CORE <<Rect>>{
        class Class_B <<Sim>>
    }
    Class_A --> Class_B
    Class_B --> Class_C
@enduml
```

Visual representation

<img src="https://github.com/MPassos/PLAR-Tool/blob/master/tutorial_images/umlclassdiagram_classes.png" width="230">