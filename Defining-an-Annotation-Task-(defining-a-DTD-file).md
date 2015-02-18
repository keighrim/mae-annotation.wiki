# Defining an Annotation Task
* Originally written by Zachary Yocum - [zyocum at brandeis dot edu](mailto:zyocum@brandeis.edu)

Creating an annotation task for MAE is fairly straightforward. The format of the input is similar to DTDs (Document Type Definitions) used for specifying XML tags. There are three main parts of task creation: the task name, the tag names, and the tag attributes. DTDs are simply text files with a `.dtd` extension–you can create them in any text editing program.


## Task Name
The task name is defined with the `!ENTITY` tag. If you wanted to create a task called “myTask”, then create the  `!ENTITY` line with “name” and the name of the task in quotes. The line to do so would look like this:

    <!ENTITY name "myTask">
    
This simply provides the name of the root tag element in the annotation XML output files. While you are revising your annotations specification, it is useful to use the task name string to store information about which version of the specification it defines. If you have several DTD versions, this will facilitate the process of determining which version a document was annotated under. That is, if go through several iterations of `myTask` , you might have several DTDs with incremental version numbers, such as `myTask_v1.0` , `myTask_v1.1` , `myTask_v2.0` etc. You can imagine that if you make revisions to your specification, but only maintain a single DTD file for your task as it evolves, it could be a major headache (for both you and your annotators) to determine which documents were covered by which iteration of your DTD. Since DTDs are simply text files, you can put them in your version control system of choice, and are encouraged to do so.


## Tag Elements
Tag elements (defined by `!ELEMENTtags`) are used to define the names of the tags being used in your annotation task and their attributes. MAE recognizes two types of tags: extent tags (tags used to label spans of text in the document) and link tags (tags that identify a relationship between extent tags).

To define an extent tag for your task, the line in your DTD will look like this:

    <!ELEMENT ExtentTagName ( #PCDATA ) >
    
while a link tag will look like this:

    <!ELEMENT LinkTagName EMPTY >
    
“`( #PCDATA )` ” indicates that the `ExtentTagNametags` will be associated with some span of text in the document, while “EMPTY” indicates `LinkTagNametags` will be used for linking other tags to one another, but will not be associated with a particular span of text.

You cannot have two tags with the same name, even if they are of different types.
Note: Currently, there are a limited number of font colors that are being assigned to tags–the colors will repeat, which may make annotation confusing if you have more than 11 tags.

## Attributes
Attributes (defined by the `!ATTLISTtags`) contain the information associated
with each tag. Some attributes are pre-defined by MAE–extent tags will always
have __id, spans, and text__ (starting from v0.10. previously: start, end, text, and id) attributes, even if they are not defined in the DTD. Link tags will always have __id and at least two arguments__, named *from* and *to* by default (starting from v0.12. previously: to, from, toText, fromText, and id) attributes.

Attributes must include the name of the element that they refer to, followed by the name of the attribute and the type of the attribute, like so:

    <!ATTLIST TagName attribute1 ( YES | NO ) #IMPLIED >
    <!ATTLIST TagName attribute2 CDATA #IMPLIED >
    
“`( YES | NO )`” defines a closed class of values that can be supplied to `attribute1` for `TagName` tags. “`CDATA`”, on the other hand, defines that the values for `attribute2` can be any character data (essentially any string entered by an annotator).

The following subsections will go over the details of the special attributes specific
to MAE annotation.

## `id` attributes

If no id attribute is created, then MAE will assume, by default, that the prefix for the ids for that tag will be the first letter of that tag name. So, for example, a tag called Verb will have the ids V1, V2, V3, etc. Id values are automatically assigned by the program to help prevent two tags having the same ID. If you want to specify your own prefix, add  prefix="`VB`" to your element attribute, like so:

    <!ATTLIST TagName id ID prefix="VB" #REQUIRED >
    
It is highly recommended that you choose your tag names, and prefixes carefully so as to make the distinctions clear to yourself and annotators. Relying on MAE to automatically prefix your tag identifiers is especially not recommended if you have multiple tag types whose names begin with the same character.

In a future version of MAE, the `#REQUIRED` and `#IMPLIED` values will have an impact on how the files are output to XML (whether an exception will be thrown if a required attribute is left blank), but in the current MAE implementation they have no effect (except for the special `start` attribute, which is discusses in the next subsection).

## `start` attribute
As previously mentioned, all extent tags have an attribute called ‘start’, which denotes the character offset index of the first character in the tag's span. It is possible in MAE to create a “non-consuming” extent tag—an extent tag that doesn’t actually span any text in the document, but instead exists as a placeholder. By default, MAE will not allow a tag to be non-consuming, but by defining an extent tag's `start` attribute as `#IMPLIED`, MAE will allow that tag to be non-consuming. For example:

    <!ATTLIST Tag1 start #IMPLIED >
    
`Tag1`, as specified, is allowed to be non-consuming. If you do not want to allow a tag to be non-consuming, it is not necessary to mention the start attribute in the DTD at all, though you may explicitly define the `start` attribute as `#REQUIRED` for the sake of clarity.

### New in v0.10
Starting from version 0.10, `spans` attribute works exactly same as `start` attribute.

__IMPORTANT NOTE: Because of this change in v0.10, XML files generated in v0.10 or later are not readable in v0.9__

## `argN` attributes

### New in v0.11
Starting from v0.11, MAE supports for creating link tags with arbitrary number of arguments. Unless specified in DTD, MAE will initiate a link tag with two default arguments, "from" and "to", just like it did in the past. To define the number of arguments of a particular type of link tag, one needs to use argN attributes in DTD. For example, to define a link tag with 4 arguments:

    <!ELEMENT LinkTagName EMPTY >
    <!ATTLIST LinkTagName arg0 IDREF #REQUIRED>
    <!ATTLIST LinkTagName arg1 IDREF #REQUIRED>
    <!ATTLIST LinkTagName arg2 IDREF #REQUIRED>
    <!ATTLIST LinkTagName arg3 IDREF #REQUIRED>

NOTE: argN attributes always have to start from 0 and take consecutive numbers.
Also one can specify names of each argument. To do that, use prefix.

    <!ELEMENT ARGUMENTS EMPTY >
    <!ATTLIST ARGUMENTS arg0 IDREF prefix="agent" #REQUIRED>
    <!ATTLIST ARGUMENTS arg1 IDREF prefix="patient" #REQUIRED>
    <!ATTLIST ARGUMENTS arg2 IDREF prefix="predicate" #REQUIRED>
    
## Attribute types
It is possible in MAE to have a set of options for an attribute value, rather than asking the annotators to fill in their own values each time. If you want to have a list of values, create the attribute and include a list of possible values enclosed with parentheses, delimited by ‘`|`’, like so:

    <!ATTLIST TagName attribute1 ( YES | NO | MAYBE ) #IMPLIED >
    
If, on the other hand, you want the annotator to be able to enter an arbitrary text value, assign the attribute's type to be `CDATA`:

    <!ATTLIST TagName attribute2 CDATA #IMPLIED >
    
Again, the `#IMPLIED` and `#REQUIRED` values for these attributes don’t currently have an impact on how MAE operates, and it is fine to not include them.

## Default Attribute Values
Starting in version 0.9, MAE allows you to set default values for any attribute by placing the desired value in quotes at the end of the attribute definition, like so:

    <!ATTLIST TagName attribute1 ( YES | NO ) #IMPLIED "YES">
    <!ATTLIST TagName attribute2 CDATA #IMPLIED "default">
    
Please note that if a list of options is defined in an attribute but the default value
does not appear in the list, MAE will not provide that default value when creating a
new tag.

## Take a look at this [sample DTD] (https://github.com/keighrim/mae-annotation/blob/master/samples/sampleTask.dtd)