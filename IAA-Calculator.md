# MAE user's guide
1. [[Introduction|Home]]
1. [[Getting Started|getting-started]]
1. [[Defining an Annotation Task|defining-dtd]]
1. [[Annotation Workflow|annotation]]
1. [[Adjudication Workflow|adjudication]]
1. IAA calculator
    1. [Inter-Annotator Agreement](#inter-annotator-agreement)
    1. [Preparing Dataset](#preparing-dataset)
    1. [How to Use](#how-to-use)
    1. [Levels and Scopes](#levels-and-scopes)

## Inter-Annotator Agreement Calculator

### Inter-Annotator Agreement
Inter-Annotator Agreement (IAA) is a measurement for the reliability of annotation project design as well as the resultant dataset. Higher agreement between different human annotators is naturally interpreted as a result from consistent task instructions, easy-to-follow guidelines, and a reliable dataset. 
As of MAE 2.1, we introduced a built-in IAA calculator to provide task designers with a quick and easy measurement of cross-tag level, individual tag-level and attribute-level agreements, thus to help project managers to spot erroneous or underspecified material in the annotation scheme.

MAE is using [`dkpro-statistics-agreement`](https://dkpro.github.io/dkpro-statistics/) library that comes with implementations of various IAA metrics from π, κ, and α families.
For details on differences between those metrics, refer to: 

* Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics*, 34(4), 555-596.

Also, for details on Java implementations of those metrics, refer to [`dkpro-statistics-agreement` website](https://dkpro.github.io/dkpro-statistics/), or:

* Meyer, C. M., Mieskes, M., Stab, C., & Gurevych, I. (2014, July). DKPro Agreement: An Open-Source Java Library for Measuring Inter-Rater Agreement. *In COLING (Demos)* (pp. 105-109).

### Preparing Dataset
To use IAA calculator in MAE, filenames in the dataset should be formatted in a specific way. 

##### All annotation files should in a single directory or subdirectories named after annotators
For example, supposed we have three annotators, `ba`, `fr`, and `ge`
The code expect the data formatted as
```
dataset (top directory)
├── ba
│   ├── document1_ba.xml
│   ├── document2_ba.xml
│   ├── document3_ba.xml
│   └── ...
├── fr
│   ├── document1_fr.xml
│   ├── document2_fr.xml
│   ├── document3_fr.xml
│   └── ...
└── ge
    ├── document1_ge.xml
    ├── document2_ge.xml
    ├── document3_ge.xml
    └── ...
```
or as
```
dataset (top directory)
├── document1_ba.xml
├── document2_ba.xml
├── document3_ba.xml
├── ...
├── ...
├── document1_fr.xml
├── document2_fr.xml
├── document3_fr.xml
├── ...
├── document1_ge.xml
├── document2_ge.xml
├── document3_ge.xml
└── ...
```
The directories should contain only those XML files (watch for OS-generated metadata files such as `desktop.ini`, `.DS_Store`). 

##### File extensions should be `XML`
All files are required to have `.xml` extensions. 

##### File name is formatted as `DOCUMENT_ANNOTATOR.xml`
A unique name associated with each document should precede an identifier for the annotator who worked on the document. Two parts should be glued with an underscore (`_`), and annotator identifiers must not include have underscores. Also note that both document IDs and annotator IDs are *case-sensitive*. Especially Windows users should pay an extra attention to file names. 

### How to Use
IAA calculator is accessible through `Mode` in the main menu. To launch the calculator, a DTD should be loaded from the main MAE first (a stand-alone version that can handle DTD intrinsically is planned).

Once in the calculator, the path to the dataset should be set first by the button on the top. 

When the user points to the location of the dataset, MAE walks through the files and identify existing annotators by their ID's. The annotator ID's will be listed up on the left side of the calculator windows. User can choose which annotators to include in the calculation (An option to automate pairwise calculation is planned).

On the center of the calculator, users can choose the way how to compute agreement for different tags - the scope, the level, and the metric to use for each tag. 
We'll talk more on scopes and levels in the next section. 

Then, additionally on the right side, users can choose which attributes they want to include in the calculation. 
By default, all attributes are selected. 
However, since not all attributes are designed to be comparable or to be relevant, users can ignore certain attributes as they want, for example, one might not want to see the agreement on `comment` attribute that they used to collect annotators' temporary notes.

When all configurations are ready, pressing `Continue` button will start calculation, which can take some time. The result is printed out in separate window as plain text.

### Levels and Scopes
**As of the MAE 2.1.2**, MAE supports the calculation of IAA on three levels and two different scopes. **Note that** currently MAE can handle IAA calculation only on extent tags.

#### Scopes of Extent Tags

##### Labeling task 
Labeling task, also known as coding annotation, is a task to categorize given documents or units into a set of categories/labels. 
For labeling tasks, we assume that the base data for annotation contains the information of segments and/or units in it. 
For example, identifying speech acts for each turn from the dialog transcription would be a lableing task only if the *turns* are already marked in the base corpus. 
That being said, MAE will consider all segments from different annotators that have completely matching extents/spans as an atomic unit to decide if annotators agreed or disagreed on that particular unit. 

Currently the MAE supports multi-π (widely known as Fleiss' Kappa) and multi-κ (also known as Hubert's Kappa) metric to measure agreement of labeling tasks, and we are working on adding more metrics, such as and weighted α.

##### Segmentation task
The scope of a segmentation (also called as a unitizing task) is to find starting and ending boundaries of *segments* of interest. 
The segmentation task can be exhaustively consuming the entire text, which means every ending boundary of a segment is the starting point of the next segment, or not. 
For example, Chinese word segmentation annotation should consume the base text completely, while marking up named entities in the given text probably does not. 
Often times, a segmentation task includes a labeling task too, such that annotators are asked to categorize a unit once they managed to identify the boundaries of it. 
(e.g. identify a named entity first, and then decide whether it is a person, a place, or an organization, etc.)

For segmentation tasks, currently the MAE supports Krippendorf's α<sub>U</sub> metric which measures the agreement of both boundaries/spans of segments and the labels given to each segment. 
Details on computing α<sub>U</sub> can be found in:

* Krippendorff, K. (2004). Measuring the reliability of qualitative text analysis data. *Quality & quantity*, 38, 787-800.

#### Agreement Levels

##### Cross-tag level
To compute agreement over multiple tags, the target tags should be on cross-tag level. 
All tags selected for this level and the same metric will be treated as a single pool for *labels*.
For example, if the task defines "person", "place", and "organization" as different extent tags and the user wants to compute *segmentation* agreement across them using Alpha-U, one must select "Cross-tag" and "Alpha-U" for all three tags. 

##### Tag-level
MAE calculates the agreement of markedness ( *for labeling tasks* ) or the agreement of spans ( *for segmentation tasks* ) on the individual tag level.

##### Attribute-level
At this most specifc level, MAE would take attribute values as *labels* and then computes agreements of markedness/spans labeled with the attribute values. 
