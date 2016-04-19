# MAE user's guide
1. [[Introduction|Home]]
1. [[Getting Started|getting-started]]
1. [[Defining an Annotation Task|defining-dtd]]
1. [[Annotation Workflow|annotation]]
1. [[Adjudication Workflow|adjudication]]
1. IAA calculator
    1. [Inter-Annotator Agreement](#inter-annotator-agreement)
    1. [Preparing Dataset](#preparing-dataset)
    1. [IAA calculator](#iaa-calculator)

## Inter-Annotator Agreement Calculator

### Inter-Annotator Agreement
Inter-Annotator Agreement (IAA) is a metric to measure the reliability of annotation project design as well the resultant dataset. Higher agreement between different human annotators is often interpreted as a consistent task definition, easier-to-follow guidelines, and a reliable dataset. MAE 2.1 contains a built-in IAA calculator to provide task designers with a quick and easy measurement of the tag-level and attribute-level agreements, and to help project managers to spot common sources of error/underspecification from the annotation scheme.

We are using [`dkpro-statistics-agreement`](https://dkpro.github.io/dkpro-statistics/) library that comes with computations of various agreement metrics, such as π, κ, and α families. For details on differences between those metrics, refer to: 

* Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics*, 34(4), 555-596.

Also, for details on Java implementations of those metrics, refer to [`dkpro-statistics-agreement` website](https://dkpro.github.io/dkpro-statistics/), or:

* Meyer, C. M., Mieskes, M., Stab, C., & Gurevych, I. (2014, July). DKPro Agreement: An Open-Source Java Library for Measuring Inter-Rater Agreement. *In COLING (Demos)* (pp. 105-109).

In the MAE 2.1.0, we started only with the calculation of Krippendorf's α<sub>U</sub> for extent tags, which measures the agreement of both segmentation/spans and the label given to each segment. Details on computing α<sub>U</sub> can be found in:

* Krippendorff, K. (2004). Measuring the reliability of qualitative text analysis data. *Quality & quantity*, 38, 787-800.


### Preparing Dataset
To use IAA calculator in MAE, filenames in the dataset should be formatted in a specific way. 

##### All annotation files should in a directory 
One needs to aggregate all files from the dataset in a directory, and the directory should contain only those files. 

##### File extensions should be `XML`
All files are required to have `.xml` extensions. 

##### File name is formatted as `DOCUMENT_ANNOTATOR.xml`
A unique name associated with each document should precede an identifier for the annotator who worked on the document. Two part should be glued by underscore ("_").

### IAA calculator
IAA calculator is accessible through `Mode` in the main menu. To launch the calculator, a DTD should be loaded within the MAE first (a stand-alone version that can handle DTD intrinsicly is on plan).

Once in the calculator, the path to the dataset should be set first by the relevant button on the top. 

On the left-side of the calculator, users can choose the way how to compute agreement for each tag. For example, a segmentation/unitization tag can use α<sub>U</sub> as its metric, while labeling/coding tag can use Fleiss' κ. **Unfortunately, current implementation only supports α<sub>U</sub> computation. Thus, for each tag, users can choose to compute IAA with α<sub>U</sub> (choose `partial match` in the drop-down menu) or ignore it (choose `ignore this`).** (all other choices are not implemented yet and will be treated as `ignore`)

Additionally, on the right side, users can choose which attributes they want to include in the computation. By default, all attributes are activated. However, since not all attributes are designed to be comparable or to be relevant, users can ignore certain attributes as they want, for example, one might not want to see the agreement on `comment` attribute which used to collect annotators' temporary memos.

When all configurations are ready, pressing `Continue` button will start calculation, which can take some time. The result is printed out in separate window as plain text.
