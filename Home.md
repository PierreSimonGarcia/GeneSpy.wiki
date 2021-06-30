---
title: "GeneSpy"
---
<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-109854586-1"></script>
<script>

  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'UA-109854586-1');
</script>


Welcome to the official GeneSpy website !

<img src="img/contexts0.png" alt="Drawing" style="width: 600px;"/>




## What is GeneSpy?

Visualization of genomic context can provide essential information to infer functional links between genes (synteny), identify genome rearrangements, separate different paralogues, improve genome annotation ...
GeneSpy is a very easy-to-use genomic context explorer developed for biologists and bioinformaticians. GeneSpy is also very flexible, can adapt to any genome (GFF file) and provides many ways to load data. Figures can be easily customized and generated in many formats, perfect for publication figures!

## Features

#### Local database

GeneSpy uses custom local databases so you can visualize contexts in any genome, whatever assembly level (Complete, Assembly, Draft, ..), taxa (all domains of life) and genome origin (NCBI genomes, newly annotated genome, ...).


#### Many input ways

* from identifiers text files
* from NCBI blastp output files
* from local blastp output files
* from GenBank files
* from keywords research
* directly from interface

#### Highly customizable

* window size
* coloration mode
    + automatic
    + targeted
    + custom
* displayed information
* arrow width
* scale

<img src="img/Custom.png" alt="Drawing" style="width: 600px;"/>

#### Many output options

* Image files
    + png
    + pdf
    + ...
* iTOL

<img src="img/illustration_itol3.png" alt="Drawing" style="width: 600px;"/>

## Documentation

For an overview of the GeneSpy features, try the [tutorial](tutorial.html).

Check the [user guide](user_guide.html) for more detailed instruction !


## What's new in GeneSpy?

version 1.1:

* A tutorial with all basic functionalities is now available!

* The documentation is now more detailed (BLASTP import, edition of strains list, edition of annotation binding, ...).

* Ability to import GenBank files to load target genes.

* The menu of strains list edition provides now a sub-selection window and an auto sampling function.

* Shortcuts have been implemented (F5, Ctrl+S, Ctrl+O, ...).

* Possibility to save/open a session is provided (save all data and options).

* Possibility to add locus tags on figure.

* All steps of database building have been improved with dedicated menus to be more flexible and user-friendly.

* The download step has been improved, giving the possibility to retry download if problem of connection occurs.

* Also, it is now possible to choose RefSeq or Genbank databases when retrieving genomes.

* Double click selects now any gene in the selection box.

* Proxies are now managed for download steps.

* The state of the database is directly displayed on the interface.

* Many minor bugs have been fixed.


## Get GeneSpy

GeneSpy is distributed under [CeCILL](http://www.cecill.info/licences/Licence_CeCILL_V2.1-en.html) licence.

For Linux:

<p><a href="GeneSpy_Linux_src_1.1.tar.gz" onClick="ga(‘send’, ‘event’, ‘GZ’, ‘Click’, ‘MacOSSRC’);">Source code for Linux</a></p>

For MacOS:

<p><a href="GeneSpy_MacOS_src_1.1.tar.gz" onClick="ga(‘send’, ‘event’, ‘GZ’, ‘Click’, ‘MacOSSRC’);">Source code for MacOS</a></p>

For Windows:

<p><a href="GeneSpy_Windows_src_1.1.tar.gz" onClick="ga(‘send’, ‘event’, ‘GZ’, ‘Click’, ‘WindowsSRC’);">Source code for Windows</a></p>

Last update : Monday, April 16th 2018.
