
# GeneSpy

</div>


Welcome to the official GeneSpy depository !

![Drawing](img/contexts0.png)

<div id="what-is-genespy" class="section level2">

## What is GeneSpy?

Visualization of genomic context can provide essential information to infer functional links between genes (synteny), identify genome rearrangements, separate different paralogues, improve genome annotation … GeneSpy is a very easy-to-use genomic context explorer developed for biologists and bioinformaticians. GeneSpy is also very flexible, can adapt to any genome (GFF file) and provides many ways to load data. Figures can be easily customized and generated in many formats, perfect for publication figures!

</div>

<div id="features" class="section level2">

## Features

<div id="local-database" class="section level4">

#### Local database

GeneSpy uses custom local databases so you can visualize contexts in any genome, whatever assembly level (Complete, Assembly, Draft, ..), taxa (all domains of life) and genome origin (NCBI genomes, newly annotated genome, …).

</div>

<div id="many-input-ways" class="section level4">

#### Many input ways

*   from identifiers text files
*   from NCBI blastp output files
*   from local blastp output files
*   from GenBank files
*   from keywords research
*   directly from interface

</div>

<div id="highly-customizable" class="section level4">

#### Highly customizable

*   window size
*   coloration mode
    *   automatic
    *   targeted
    *   custom
*   displayed information
*   arrow width
*   scale

![Drawing](img/Custom.png)

</div>

<div id="many-output-options" class="section level4">

#### Many output options

*   Image files
    *   png
    *   pdf
    *   …
*   iTOL

![Drawing](img/illustration_itol3.png)

</div>

</div>

<div id="documentation" class="section level2">

## Documentation

For an overview of the GeneSpy features, try the [tutorial](tutorial.html).

Check the [user guide](user_guide.html) for more detailed instruction !

</div>

<div id="whats-new-in-genespy" class="section level2">

## What’s new in GeneSpy?

version 1.2:

*   Several bugs have been fixed.

*   Ability to change the name of genes when customizing colors of genes from a file.

version 1.1:

*   A tutorial with all basic functionalities is now available!

*   The documentation is now more detailed (BLASTP import, edition of strains list, edition of annotation binding, …).

*   Ability to import GenBank files to load target genes.

*   The menu of strains list edition provides now a sub-selection window and an auto sampling function.

*   Shortcuts have been implemented (F5, Ctrl+S, Ctrl+O, …).

*   Possibility to save/open a session is provided (save all data and options).

*   Possibility to add locus tags on figure.

*   All steps of database building have been improved with dedicated menus to be more flexible and user-friendly.

*   The download step has been improved, giving the possibility to retry download if problem of connection occurs.

*   Also, it is now possible to choose RefSeq or Genbank databases when retrieving genomes.

*   Double click selects now any gene in the selection box.

*   Proxies are now managed for download steps.

*   The state of the database is directly displayed on the interface.

*   Many minor bugs have been fixed.

</div>

<div id="get-genespy" class="section level2">

## Get GeneSpy

GeneSpy is distributed under [CeCILL](http://www.cecill.info/licences/Licence_CeCILL_V2.1-en.html) licence.

For Linux:

[Source code for Linux](GeneSpy_Linux_src_1.2.tar.gz)

For MacOS:

[Source code for MacOS](GeneSpy_MacOS_src_1.2.tar.gz)

For Windows:

[Source code for Windows](GeneSpy_Windows_src_1.2.tar.gz)

Last update : Monday, April 16th 2018.

</div>

© Pierre Garcia. Powered by [RMarkdown](http://rmarkdown.rstudio.com/).

</div>

</div>

</div>

<script>// add bootstrap table styles to pandoc tables function bootstrapStylePandocTables() { $('tr.header').parent('thead').parent('table').addClass('table table-condensed'); } $(document).ready(function () { bootstrapStylePandocTables(); });</script> <script>(function () { var script = document.createElement("script"); script.type = "text/javascript"; script.src = "https://mathjax.rstudio.com/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"; document.getElementsByTagName("head")[0].appendChild(script); })();</script>