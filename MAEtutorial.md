<!--[TOC]-->

#Introduction to MAE
Author: Zachary Yocum

Contact: [zyocum@brandeis.edu](mailto:zyocum@brandeis.edu)

##What is MAE?
MAE (Multi-document Annotation Environment) is a software annotation tool originally created by [Amber Stubbs](http://amberstubbs.net), a Brandeis alumna, for use in her dissertation research.[^mae_footnote] It is written in Java, with a MySQLite database back end.[^mysql-back-end_footnote]

##Why use MAE?
1. MAE allows users to define their own annotation tasks, annotate plain-text extent tags, construct non-consuming tags, and easily create links between tags.
2. MAE's output format consists of annotations in stand-off XML which adheres to LAF guidelines.[^laf_footnote] While it does not enforce strict rules for annotation schemes, it is relatively easy to set up and start running.
3. There is a companion tool for MAE, also written by Amber Stubbs, called MAI (Multi-document Adjudication Interface)[^mai_footnote].  MAI allows for quickly adjudicating multiple annotations of the same document created with MAE.

##Why not to use MAE?
1. MAE is written in Java, and while this allows for it to be run under sundry computer architectures and operating systems, it may not be feasible for any given group of annotators for each of them to have access to a platform capable of running the tool.
2. MAE was written with single-layer annotation tasks in mind.  If your task will involve multiple annotation layers, MAE may not be suited to your task.

##Dependencies
Before running MAE, make sure you have Java installed.  This will vary depending on your platform, but the current version of MAE (v0.9.6 as of this document's creation), supports Java SE 6 or higher under Windows and most Unix-like operating systems and Java SE 5 or higher under OS X.

##Acquiring MAE Application and Source Code
You can download MAE, its documentation[^documentation_footnote], and project source files from its Google Code [project page](https://code.google.com/p/mae-annotation/).  You can also acquire MAE's sister tool, MAI (Multi-annotator Adjudication Interface) from its own [project page](https://code.google.com/p/mai-adjudication/).

##Running MAE
Once you have downloaded the archived distribution for MAE, extract its contents.  To jump right in, you can run the tool from the executable `.jar` file. You can do this via a graphical launcher, or, if you prefer, you can navigate to the directory of the executable and run MAE from the command line:[^cli_footnote]
	  
	  $ java -jar mae_v0.9.6.jar

Although running the tool itself requires no further setup, when you first run an instance of MAE you will be presented with MAE's main window as shown in the following screenshot:
![image](Main-Window.PNG)

##Setting Up an Annotation
To begin performing annotation, we first need to provide MAE with two items:

1. A definition of the annotation task
2. A document to perform the annotation task on

Since MAE is a general purpose annotation tool, before any annotation can be performed, you must first define your annotation task by creating what is essentially a [Document Type Definition (DTD)](https://en.wikipedia.org/wiki/Document_Type_Definition).  A DTD is a set of markup declarations that define precisely what elements are allowed in a document, and what those elements' contents and attributes are.

##Defining your own Annotation Task[^credit_footnote]Creating an annotation task for MAE is fairly straightforward. The format of the input is similar to DTDs (Document Type Definitions) used for specifying XML tags. There are three main parts of task creation: the task name, the tag names, and the tag attributes. DTDs are simply text files with a `.dtd` extension–you can create them in any text editing program.
###Task NameThe task name is defined with the `!ENTITY` tag. If you wanted to create a task called “myTask”, then create the `!ENTITY` line with “name” and the name of the task in quotes. The line to do so would look like this:	<!ENTITY name "myTask">This simply provides the name of the root tag element in the annotation XML output files.  While you are revising your annotations specification, it is useful to use the task name string to store information about which version of the specification it defines.  If you have several DTD versions, this will facilitate the process of determining which version a document was annotated under.  That is, if go through several iterations of `myTask`, you might have several DTDs with incremental version numbers, such as `myTask_v1.0`, `myTask_v1.1`, `myTask_v2.0` etc.  You can imagine that if you make revisions to your specification, but only maintain a single DTD file for your task as it evolves, it could be a major headache (for both you and your annotators) to determine which documents were covered by which iteration of your DTD.  Since DTDs are simply text files, you can put them in your version control system of choice, and are encouraged to do so.###Tag ElementsTag elements (defined by `!ELEMENT` tags) are used to define the names of the tags being used in your annotation task and their attributes. MAE recognizes two types of tags: extent tags (tags used to label spans of text in the document) and link tags (tags that identify a relationship between extent tags).
To define an extent tag for your task, the line in your DTD will look like this:
	<!ELEMENT ExtentTagName ( #PCDATA ) >
while a link tag will look like this: 
	<!ELEMENT LinkTagName EMPTY >“`( #PCDATA )`” indicates that the `ExtentTagName` tags will be associated with some span of text in the document, while “`EMPTY`” indicates `LinkTagName` tags will be used for linking other tags to one another, but will not be associated with a particular span of text.
You cannot have two tags with the same name, even if they are of different types. Note: Currently, there are a limited number of font colors that are being assigned to tags–the colors will repeat, which may make annotation confusing if you have more than 11 tags.###AttributesAttributes (defined by the `!ATTLIST` tags) contain the information associated with each tag. Some attributes are pre-defined by MAE–extent tags will always have `start`, `end`, `text`, and `id` attributes, even if they are not defined in the DTD. Link tags will always have `to`, `from`, `toText`, `fromText`, and `id` attributes.Attributes must include the name of the element that they refer to, followed by the name of the attribute and the type of the attribute, like so:
	<!ATTLIST TagName attribute1 ( YES | NO ) #IMPLIED >
		<!ATTLIST TagName attribute2 CDATA #IMPLIED >“`( YES | NO )`” defines a closed class of values that can be supplied to `attribute1` for `TagName` tags.  “`CDATA`”, on the other hand, defines that the values for `attribute2` can be any character data (essentially any string entered by an annotator).The following subsections will go over the details of the special attributes specific to MAE annotation.####`id` attributesIf no id attribute is created, then MAE will assume, by default, that the prefix for the ids for that tag will be the first letter of that tag name. So, for example, a tag called Verb will have the ids V1, V2, V3, etc. Id values are automatically assigned by the program to help prevent two tags having the same ID. If you want to specify your own prefix, add `prefix="VB"` to your element attribute, like so:	<!ATTLIST TagName id ID prefix="VB" #REQUIRED >It is highly recommended that you choose your tag names, and prefixes carefully so as to make the distinctions clear to yourself and annotators.  Relying on MAE to automatically prefix your tag identifiers is especially not recommended if you have multiple tag types whose names begin with the same character.
In a future version of MAE, the `#REQUIRED` and `#IMPLIED` values will have an impact on how the files are output to XML (whether an exception will be thrown if a required attribute is left blank), but in the current MAE implementation they have no effect (except for the special `start` attribute, which is discusses in the next subsection).####`start` attributeAs previously mentioned, all extent tags have an attribute called ‘`start`’, which denotes the character offset index of the first character in the tag's span. It is possible in MAE to create a “non-consuming” extent tag—an extent tag that doesn’t actually span any text in the document, but instead exists as a placeholder. By default, MAE will not allow a tag to be non-consuming, but by defining an extent tag's `start` attribute as `#IMPLIED`, MAE will allow that tag to be non-consuming. For example:	<!ATTLIST Tag1 start #IMPLIED >`Tag1`, as specified, is allowed to be non-consuming. If you do not want to allow a tag to be non-consuming, it is not necessary to mention the start attribute in the DTD at all, though you may explicitly define the `start` attribute as `#REQUIRED` for the sake of clarity.####Attribute typesIt is possible in MAE to have a set of options for an attribute value, rather than asking the annotators to fill in their own values each time. If you want to have a list of values, create the attribute and include a list of possible values enclosed with parentheses, delimited by ‘` | `’, like so:	<!ATTLIST TagName attribute1 ( YES | NO | MAYBE ) #IMPLIED >If, on the other hand, you want the annotator to be able to enter an arbitrary text value, assign the attribute's type to be `CDATA`:	<!ATTLIST TagName attribute2 CDATA #IMPLIED >Again, the `#IMPLIED` and `#REQUIRED` values for these attributes don’t currently have an impact on how MAE operates, and it is fine to not include them.####Default Attribute ValuesStarting in version 0.9, MAE allows you to set default values for any attribute by placing the desired value in quotes at the end of the attribute definition, like so:	<!ATTLIST TagName attribute1 ( YES | NO ) #IMPLIED "YES">	<!ATTLIST TagName attribute2 CDATA #IMPLIED "default">Please note that if a list of options is defined in an attribute but the default value does not appear in the list, MAE will not provide that default value when creating a new tag.

###Sample DTD
Since the previous subsections broke down the DTD creation process into small steps, this section provides a small, but complete DTD example including extent and link tags with different attributes.  The following is what a DTD file's contents might look like (this is an overly simplified task intended only for the purposes of illustration):

	<!ENTITY name "ExampleTask">
	
	<!ELEMENT NOUN ( #PCDATA ) >
	<!ATTLIST NOUN start #IMPLIED >	
	<!ATTLIST NOUN type ( person | place | thing | other ) #IMPLIED "other" >
	<!ATTLIST NOUN comment CDATA "default value" >
	
	<!ELEMENT VERB ( #PCDATA ) >
	<!ATTLIST VERB tense ( past | present | future | none ) #IMPLIED >
	<!ATTLIST VERB aspect ( simple | progressive | perfect | perfect progressive ) #IMPLIED "perfect progressive" >
	
	<!ELEMENT MODIFIER ( #PCDATA ) >
	<!ATTLIST MODIFIER type ( adjective | adverb ) #IMPLIED >
	
	<!ELEMENT ACTION EMPTY >
	<!ATTLIST ACTION relationship ( performs | performed_by ) #IMPLIED >
	
	<!ELEMENT DESCRIPTION EMPTY >
	<!ATTLIST DESCRIPTION relationship ( describes | described_by ) >

##Annotation Procedure

###Loading a DTD
Once you have a valid DTD, you can load it into MAE from the `File > Load DTD` menu option in the main window:

![image](Load-DTD.PNG)

Once your DTD is loaded, the lower section of MAE's window will be populated with tables for each  extent tag type and link tag type that your DTD specified:

![image](Tag-Type-Tables.PNG)

###Loading a Document
The next step is to load a plain-text document to begin annotating.  Do this from the `File > Load File` menu option:

![image](Load-File.PNG)

Once loaded, the text will be displayed in the upper section of the main window's interface:

![image](Text-Display.PNG)

(Please don't blame this author for Amber Stubb's anti-humor example.)

###Annotating Extent Tags
MAE's graphical annotation interface is largely cursor driven.  To annotate an extent tag, click and drag the cursor over the characters in the upper section of the main window to select the span of text you intend to tag.  Once a span is selected, right-click[^right-click_footnote] in the highlighted region and a drop-down menu will be presented from which you can choose which extent tag type to assign:

![image](Tag-Type-Selection.PNG)

###Annotating Non-consuming Tags
MAE allows for the creation of tag elements that are not associated with any textual extent.  This can be useful for any number of reasons, which would need to be explained in a set of annotation guidelines, depending on the task specification.  Unlike normal extent tags, which are created by highlighting textual extents, non-consuming tags are created from the `NC elements` menu item:

![image](NC-Elements.PNG)

Note that the `start` and `end` attributes for non-consuming tags are automatically set to values of `-1`.  Additionally, the `text` attribute will contain an empty string, since there is no span of text associated with the tag.  For this reason, it is important for the task specification to include a `comment` attribute for non-consuming tag types.  The value of the `comment` attribute can be filled with commentary explaining the motivation for creating the non-consuming tag.  In fact, a `comment` attribute is highly recommended for all tag types, whether non-consuming or not.  Without a `comment` attribute, the only way to distinguish non-consuming tags from one another are their `id` attribute identifiers which are not very helpful to a human annotator or adjudicator.  For instance, in the following screenshot, it's impossible to tell why the non-consuming `NOUN` tags `N3` and `N4` were tagged:

![image](Non-Consuming-Tag-Entries.PNG)

###Annotating Link Tags
In MAE, link tags are created by associating two existing extent tags together.  The interface for link creation is a multi-step process:

1. Left-click once on some whitespace in the upper section of the main window's interface to ensure you are beginning the link creation for a fresh link.
2. ⌃-left-click (control-click) on the extent of an existing tag that will be the `from` extent tag in the link. If under OS X, use ⌘-left-click (command-left-click) instead of ⌃.
3. ⌃-left-click on the extent of an existing tag that will be the `to` extent tag in the link. (again, use ⌘-left-click under OS X).

If you performed the steps correctly, a link creation window will appear from which you can select the link type as well as confirm the `to` and `from` tags you specified.  Since non-consuming tags can't be targeted by clicking on extents in the text, if you need a non-consuming tag to participate in a link, the link creation window gives you the option to select from any existing non-consuming tags.  The link creation window looks like this:

![image](Link-Creation-Window.PNG)

When you have specified all the values, click the “Create Link” button at the bottom of the window and a link tag entry will appear under the appropriate link type's table:
![image](Link-Entry.PNG)


###Annotating Tag Attributes
Selecting the type for a tag will add an entry in that tag type's table.  Any default attribute values will be automatically filled.  Attributes which do not have a default value will be left unspecified.  To modify an attribute's value, click on its cell in the table.  If an attribute's possible values have been pre-defined in the DTD, the possible values will be listed in a drop-down menu.  Otherwise, the cell can be filled by typing in the data:

![image](Attribute-Annotation.PNG)

##Annotation Output

###Saving an Annotation Session
To save an annotation, choose `File > Save File as XML` from the main menu:

![image](Save-to-XML.PNG)

###XML Output
Any XML documents you save from an MAE annotation session can be reloaded into MAE.  Instead of choosing a plain-text document from the `Load File` menu, you would load an XML document.  This way you can save your work and come back to it as many times as you like.

An example of an XML document's contents might look like this:

    <?xml version="1.0" encoding="UTF-8" ?>
    <NounVerbTask>
    <TEXT><![CDATA[
    A banana walked into a bar and said to the bartender, "Give me a glass of water." The bartender didn't laugh at all because it wasn't funny, but he did give the banana a glass of water.
    ]]></TEXT>
    <TAGS>
    <NOUN id="N0" start="3" end="9" text="banana" type="thing" comment="default value" />
    <NOUN id="N1" start="24" end="27" text="bar" type="place" comment="default value" />
    <NOUN id="N2" start="44" end="53" text="bartender" type="person" comment="default value" />
    <NOUN id="N3" start="-1" end="-1" text="" type="other" comment="Implict subject 'you' for the imperative 'give' in '... Give me a glass of water.'" />
    <NOUN id="N4" start="61" end="63" text="me" type="thing" comment="default value" />
    <NOUN id="N5" start="66" end="71" text="glass" type="thing" comment="default value" />
    <NOUN id="N6" start="75" end="80" text="water" type="thing" comment="default value" />
    <VERB id="V0" start="10" end="16" text="walked" tense="past" aspect="simple" />
    <VERB id="V1" start="32" end="36" text="said" tense="past" aspect="simple" />
    <VERB id="V2" start="56" end="60" text="Give" tense="future" aspect="simple" />
    <ACTION id="AC0" fromID="V0" fromText="walked" toID="N0" toText="banana" relationship="performed_by" />
    <ACTION id="AC1" fromID="V2" fromText="Give" toID="N3" toText="" relationship="performed_by" />
    </TAGS>
    </NounVerbTask>

Note how the original document's contents are wrapped with the `<TEXT>…</TEXT>` markup tags and the annotation itself is distinct, wrapped with the `<TAGS>…</TAGS>` markup tags.

##Pitfalls
It is extremely important to note that an XML document created under a given DTD may not load under a different DTD. This will be dependent on how the DTDs differ, but in general, adding new elements to your DTD will not invalidate XML documents created under previous DTDs.  Removing or modifying existing elements or attributes, however, may result in XML documents created under previous DTD versions to be incompatible with the newly modified DTD.  Depending on the dependencies between the tags in your task, you will want to have a clear idea of what the consequences of modifying your DTD will be before you do it.

As mentioned previously, MAE uses a MySQLite database back-end keeping track of the tag attribute tables.  If, for any reason, MAE is unable to write to the database file, you will not be able to perform any annotations.  Be sure to run MAE from a directory where it is permissible to write to the database and don't manipulate that directory or the `.db` file during your annotation session.

The process of creating annotations with MAE is a form of data entry.  Just like typing up a paper or writing a program, if you happen to close an annotation session without saving, your data will be lost.  Save to XML often to avoid accidental data loss, and be careful not to clobber your existing `.xml` files where your annotation data will be stored.

<!--Footnotes-->

[^mae_footnote]:Amber Stubbs. ["MAE and MAI: Lightweight Annotation and Adjudication Tools".](https://aclweb.org/anthology-new/W/W11/W11-0416.pdf) In 2011 Proceedings of the Linguistic Annotation Workshop V, Association of Computational Linguistics, Portland, Oregon, July 23-24, 2011.

[^laf_footnote]: [Linguistic Annotation Framework](http://www.iso.org/iso/catalogue_detail.htm?csnumber=37326)

[^mysql-back-end_footnote]: The SQLiteJDBC driver is created by David Crawshaw and [available on GitHub](https://github.com/crawshaw/sqlitejdbc).

[^mai_footnote]: MAI is available for [download](https://code.google.com/p/mai-adjudication/) as well .

[^cli_footnote]: The command line instructions in this document assume you are running in `bash`.  Running MAE from the command line will print Java console messages to `stderr`, so it is recommended to run it from the command line if you are comfortable with Java.

[^right-click_footnote]: If you don't have a two-button mouse, a secondary click can usually be performed with a normal click in combination with a modifier key.

[^credit_footnote]: This section has been excerpted directly from Amber Stubbs' MAE user guide document.

[^documentation_footnote]: MAE is distributed with documentation that overlaps largely with this document.