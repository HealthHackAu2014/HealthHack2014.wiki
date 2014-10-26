Silent Hackers - DNAlyse
============

Our lab needs an automated way of comparing sequencing results to a template, identifying the point mutations and amino acid substitutions, and presenting the analyses in an appropriate table format

Team name & bio
-----

* Dr Tyani Chan
* Arun Reddy - Programmer
* Shantala Lohit - Business Analyst

The Problem
----------
Our lab needs an automated way of comparing sequencing results to a template, identifying the point mutations and amino acid substitutions, and presenting the analyses in an appropriate table format

The Solution
-------------

A simple, easy to use windows program to help automate all of the manual tasks like reading chromatograms, assessing their quality, comparison with the wild type sequence and also translate results into amino acids and identify mutations.

Application/Relevance
-------
The application would have the ability to:

#### Import AB1 file and display 
* The nucleotide sequence
* Confidence scores
* Location of the nucleotides
* Read Quality derived by the program based on confidence scores and the co-ordinates

#### Summary with
* Total bases, good and bad
* Overall read quality computed by the program

#### **Provide sequence comparison results**
**DNA Sequence Results**
* Displays DNA sequencing results after alignment
* Displays the matched DNA sequence in bold with start and end positions of the match
* Displays mutations in the matched DNA sequence highligted in red background
* Displays the average confidence score of the matched sequence

#### **Translation results**
* Displays DNA sequence translated to Amino acid sequence
* Displays mutations in the amino acid sequence in red background
* Displays the number of mutations 

#### Bulk Upload
* The user can select more than one file at a time
* Separate reports containing DNA and Amino acid sequences and mutations are produced for good and bad input files.

Describe how your project is saving the world.
-------

* Researcher will only have to enter the AB1 file and the wild type SEQ file and the program provides the sequence matching results and location of mutations
* Researcher no longer has to study the chromatogram as the summary section provides the read quality (overall and per base) which currently requires researcher time and effort
* Researcher can simultaneously study multiple files using the Bulk upload feature
* Provides AB1 file analysis with the read quality
* The AB1 file details can be copied to an excel in user readable form for further analysis
* Tool displays the global aligned sequence and the best match with mutations in a easy to read format
* Tool provides the amino acid sequence and the mutations in a easy to read format aligned to the wild type
* Time and money savings for the institutes and also to their clients

Datasets
-------

* AB1 files
* SEQ files
Courtesy of Dr. Tyani Chan

Links
-----

+ Link to [Google Code repository](https://dnalyse.googlecode.com/svn/trunk/)
+ Link to [running examples](https://dnalyse.googlecode.com/svn/trunk/)
+ Link to [youtube video](http://youtu.be/qc-S8wh9sw4)
+ Link to [User guide]https://dnalyse.googlecode.com/svn/trunk/DNAlyse/HealthHack2014/HealthHack2014/UserGuide.ppt)

**You need a video uploaded for us to present at closing!**

Tech stack
------

#### Windows forms application
* Built using C# .NET

#### Tools used
* SharpDevelop
* Notepad++

#### Data sets
* AB1 files
* SEQ files

Future functionality
--------

Batch job to handle multiple AB1 files simultaneously