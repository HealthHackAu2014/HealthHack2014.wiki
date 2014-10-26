VLSCI Bioinformatics Pipeline
============

![This is not a pipe.](https://upload.wikimedia.org/wikipedia/en/b/b9/MagrittePipe.jpg)

Developers
----------
+ Timothy Rice
+ Ross Anderson
+ Mike Walsh


The Problem
----------

Whole genome sequencing experients involve complicated workflows broken down into a sequence of stages.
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

Describe your solution.

Application/Relevance
-------

Describe how your project is saving the world.

Datasets
-------

Links to datasets used.


Links
-----

+ Link to [github repository](http://example.com)
+ Link to [running examples](http://example.com) where appropriate
+ Link to [youtube video](http://youtu.be/9FPBMUOvRvM?list=PLbgGuZGAyeYXTJHqbZgd29CPSCies1WSR)

**You need a video uploaded for us to present at closing!**

Tech stack
------

+ Tech X
+ Tech Y

Tradeoffs/analysis
-----

What went well, what would you have done better?

Future functionality
--------

What do you want to do next?
