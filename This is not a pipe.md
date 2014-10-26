"This is not a pipe": VLSCI Bioinformatics Pipeline
============

![This is not a pipe.](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)

Developers
----------
+ Mike Walsh
+ Ross Anderson ([@evadoross](https://twitter.com/evadoross), [Linkedin](https://au.linkedin.com/pub/ross-anderson/57/ab3/353))
+ Timothy Rice ([@0x7472](https://twitter.com/0x7472))

The Problem
----------

Whole genome sequencing experiments involve complicated workflows broken down into a sequence of stages.
The analysis at any specific stage consists of inputting data from one file and outputting it to another.
That output file is then used as the input for the next stage.

When all these stages are chained together, they are referred to as a pipeline.
Pipelines are often very complicated, but it is necessary to be able to
change them for each new analysis.

[Rubra](https://github.com/bjpop/rubra.git) is one pipeline management tool 
in use at [VLSCI](https://vlsci.org.au).
Unfortunately, it is not straightforward to configure Rubra,
especially for people from non-computational backgrounds.
It would also be desirable to be able to control or query Rubra after it has launched.
Finally, the current logging and error output of Rubra is inadequate and disorganised.

Our goal is to make some progress on improving Rubra in these areas.


The Solution
-----------

We were only able to progress part way towards delivering a final solution.
We did formulate an approach for job control but were unable to complete the implementation.
The approach we had in mind was to write a command shell with the ability to query and control jobs.
This would be done using threading and message queues, which were not previously employed in Rubra.
We have finished prototyping Rubra with threads.

Application/Relevance
-------

The work we have completed so far could be used as seed for developing
a more complete pipeline control solution.
It would be feasible for a postgraduate student or VLSCI intern to pick up the work
to date and flesh it out more fully.

Datasets
-------

Rubra itself contains a basic example.
We were also provided with a 
[fruit fly genome](ftp://ftp.flybase.net/genomes/dmel/dmel_r5.54_FB2013_06/fasta/dmel-2L-chromosome-r5.54.fasta.gz)
in FASTA format.


Links
-----

+ Link to [github repository for Rubra](http://github.com/bjpop/rubra.git).


Tech stack
------

+ [Ruffus library for python](https://www.ruffus.org.uk)
+ [Distributed Resource Management Application API (DRMAA)](http://www.drmaa.org/)

Tradeoffs/analysis
-----

What went well, what would you have done better?

Future functionality
--------

What do you want to do next?
