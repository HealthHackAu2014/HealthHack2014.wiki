An online pedigree drawing tool that can be linked to patient data
============

Presented by: Professor Andreas Zankl, Garvan Institute
-----

#### Team: 

* Andrej Griniuk, Developer
* Christopher Michaelides, UX/UI

The Problem
----------

A frequent task in clinical genetics and genetics research is the tracking of clinical features through patient families and linking them to genetic variants. This is frequently conducted through pedigree drawings (family trees). Unfortunately, due to the lack of easy-to-use pedigree drawing programs, this is usually done manually on a piece of paper. This makes pedigree drawings difficult to edit, manipulate and also precludes any computational analysis. For example, you cannot click on an individual in a paper-drawn pedigree to open the associated database record.

The Phenotips Project has a nice pedigree drawing tool, but its not freestanding. The Phenotips Team has been planning to make it freestanding, there is already an open issue on their Github page: https://github.com/phenotips/phenotips/issues/841 . I have contacted the Phenotips Team and they would be pleased if we could help them with this task. They will participate remotely and answer questions
etc.

The Solution
-----------

A prototype tool which will allow researchers and clinicians to compile pedigree drawings and export the diagram information in a standard file format. The tool is easy to use and integrate into existing frameworks.
- In line with pedigree drawing conventions
- Editable
- Exportable
- Stand-alone
- Multiplatform (Mac, PC, Tablets, Browser)
- Ready to use now
 
#### This prototype tool helps you to create a pedigree tree: 
* male and female entities;
* identify deceased entities; 
* entities affected by diseases;
* specify relationships: parent, child, siblings;
* import and export your work in a nice PED format.

-------

Describe how your project is saving the world.

The ability to compile accurate clinician data records will lead to better outcomes for patients.
An improvement from the base solution of a hand-drawn pedigree diagrams to an editable diagram tool is a marked improvement in terms of time to generate and functionality.
It can be used to compile pedigree diagrams for any condition and any medical field that requires such diagrams.

Links
-----

+ Link to [github repository](https://github.com/panogram/panogram)
+ Link to [Desktop versions (Mac & PC)](https://github.com/panogram/panogram/releases)
+ Link to [Web App version](http://www.panogram.org/panogram/)
+ Link to [youtube video](http://youtu.be/SOY9mx1irnY)

Tech stack
------

+ [Phenotips](https://github.com/phenotips/phenotips)
+ HTML, CSS, JavaScript
+ [node-webkit](https://github.com/rogerwang/node-webkit)

Tradeoffs/analysis
-----

Since we wanted to produce a finalised software application that could be downloaded at the end of the HealthHack and used by researchers right away, Time was of the essence, and we ensured that we could deliver a working solution to meet the direct needs of our problem owner. We were able to achieve all the scope requested by our problem owner. And was able to test for install to Mac and PC.

Future functionality
--------
