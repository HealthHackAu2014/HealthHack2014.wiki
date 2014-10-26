Epilepsy Case Management Team
============

Use this as a template for your team's page.

Team name & bio
-----

+ [Lachlan](https://twitter.com/datakid23) (Datakid) - data master
+ Taylor Griffin - developer
+ Stuart Harris - developer

The Problem
----------

Clinicians and medical scientists that work with largely qualitative data sets have trouble visualising the data that they have. Currently residing in xlsx files, transforming the data into something that is easier to visualise and use is difficult and time consuming. Potentially important conclusions are missed when the data looks like this
![The Matrix](http://i1-win.softpedia-static.com/screenshots/SP-Matrix-Screensaver_1.png)

The Solution
-----------

We have moved the data into a database, with Django modelling the data and providing the ability for more data to be added relatively easily.

Ember.js and D3.js are used to turn that data into automatically generated graphs per patient. 

Application/Relevance
-------

In particualr, this project gives clinicians the ability to quickly and easily visualise a patient's longitudinal seizure, surgery and medication history. The visuals give a quick view of how medication has changed frequency or severity of seizures experienced.

Further work on this project would involve providing more generic visuals on seizures per patient per medication and dosage level and any other slice and dice of the information that the clinician or medical scientist was looking for.

Datasets
-------

Provided by Project owners


Links
-----
+ Link to [github repository](https://github.com/datakid/hh2014-epilepsy/)
+ Link to [clone github repository](https://github.com/datakid/hh2014-epilepsy.git)
+ Link to [Epilepsy Case Management Admin Demo](http://115.146.95.69:8000/admin/) login demo/demo
+ Link to [ECM Front End](http://115.146.95.69:8000/records/patient-list/)
+ Link to [youtube video](http://youtu.be/9FPBMUOvRvM?list=PLbgGuZGAyeYXTJHqbZgd29CPSCies1WSR)

**You need a video uploaded for us to present at closing!**

Tech stack
------
+ Ubuntu hosted by Nectar
+ Python 2.7 language
+ Django web framework
+ Sqlite3 database
+ Ember javascript SPA framework
+ D3 javascript visualisation frameworks.

Tradeoffs/analysis
-----

What went well, what would you have done better?

Future functionality
--------

What do you want to do next?