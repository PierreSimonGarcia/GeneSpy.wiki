

# GeneSpy tutorial

</div>


This tutorial will cover most features of GeneSpy, from database preparation to iTOL figures generation.

As an example, we will study the genomic context of FtsZ coding gene in some Deinococcus-Thermus. In this tutorial, you will created such a figure:

![Drawing](img/Example_figure.png)

A set of all needed files is located in GeneSpy/test/.

<div id="first-step-building-a-local-database" class="section level2">

## First step: Building a local database

We need to build a local database composed of GFM files and a list of strains. The construction of database is composed of 3 main steps: * GFF and assembly report files download * GFM construction * list of strains construction.

<div id="using-the-3-in-1-module" class="section level3">

### Using the “3 in 1” module

To facilitate the database building process, we will use the “3 in 1 module” with a NCBI FTP links file already downloaded, “NCBI_FTP_links_test.csv” (see section [3 in 1 module of database construction](user_guide.html#3_in_1_module_of_database_construction) of the user guide for instructions on how to build your own). This file contains FTP links to 5 genomes: Deinococcus deserti VCD115, Deinococcus geothermalis DSM 11600, Deinococcus radiodurans R1, Thermus aquaticus Y51MC23 and Thermus thermophilus HB8.

![Drawing](img/tuto0.png)

1.  Open GeneSpy.py with python and go to Menu>Database>Basic database building.

2.  Select RefSeq.

3.  Select the “test/NCBI_FTP_links_test.csv” file.

4.  Select the destination repertory (test/Database/ is provided for this purpose).

5.  Click Go!

6.  Wait…

If no connection problem occurred, a database has been built in the directory that you selected! Furthermore, with the “3 in 1” module, the database is automatically selected.

</div>

<div id="looking-at-the-output" class="section level3">

### Looking at the output

Results of all steps of database building are displayed in the dialog box :

![Drawing](img/tuto1.png)

*   First line: information about download: 5/5 of GFF files and 5/5 of Assembly reports have been successfully downloaded.

*   Second line: information about list creation: 5/5 of strains names have been found from Assembly reports.

*   Third line: information about format: 5/5 of GFF have been formatted and converted in GFM.

*   Last lines: GeneSpy has selected this database.

The database directory should now contain these files :

![Drawing](img/tuto2.png)

Each GFM file contains all genes of a genome. The list of strains contains the link between GFM files and the strains’ names that will be displayed. The SQL file will be used by GeneSpy to search genes more efficiently.

The state of database is permanently displayed in the box “Database”:

![Drawing](img/dtabase_state.png)

clicking on it displays the list of Assembly numbers and their state (orphan GFM files, orphan strains in list or overlaping genomes).

</div>

<div id="editing-the-strain-list" class="section level3">

### Editing the strain list

You can easily look at the list of strains in Menu>Edit>Strains list.

![Drawing](img/ELmenu.png)

From here, you can edit the names of the strains that will be displayed in your context figures but also make a subselection of genomes.

</div>

</div>

<div id="second-step-finding-target-genes" class="section level2">

## Second step: Finding target genes

GeneSpy provides many ways to find genes.

<div id="from-a-keyword-research" class="section level3">

### from a keyword research

1.  Open Search window in Menu>Search.

2.  Leave the species field empty to query all database.

3.  Type “FtsZ” in “keywords” field.

4.  Press Enter or click on “Search from keywords”.

![Drawing](img/tuto4.png)

1.  Click on “Add to selection”, Target genes appear in Selection box.

![Drawing](img/tuto5.png)

1.  Load selection : Contexts are displayed!

![Drawing](img/tuto6.png)

As you can see, FtsZ coding gene is located in the middle of the figure and is colored in black. Target genes are always placed in the middle of the figure.

</div>

<div id="from-a-blastp-at-ncbi" class="section level3">

### from a BLASTP at NCBI

You can find a target gene using a BLASTP performed at the NCBI. A BLAST result file is already prepared for this tutorial. We performed a BLASTP search on the NCBI website using the FtsZ protein sequence from Thermus thermophilus HB8 (YP_144355.1) as query against the database “nr” of “Deinococcus-Thermus” (see User guide>Search target genes>From a NCBI BLASTP result). The results have been downloaded in XML format (Input_file_BLASTP_NCBI_test.xml).

![Drawing](img/tuto7.png)

1.  To reset the gene selection from last step, use the “clear selection” in the main window.

2.  In the “Search” window, clear the Search results of the last step (using the “Clear” button).

3.  Click on “from NCBI BLASTP output” in Search window.

4.  Select “RefSeq” (the database you used to build GeneSpy’s database).

5.  Select “test/Input_file_BLASTP_NCBI_test.xml”. Target genes should now appear in Search text box.

6.  Click “Add to selection”. As before, target genes should appear in Selection box in the main window.

![Drawing](img/tuto5.png)

1.  Click “load selection” : Contexts are displayed!

![Drawing](img/tuto6.png)

</div>

<div id="from-a-local-blastp" class="section level3">

### from a local BLASTP

You can find a target gene using a local BLASTP performed on your computer. As always, an example file have been prepared for this tutorial (“Input_file_local_BLASTP_test.txt”). To build your own, see the [Using local BLAST result](index.html#Using_local_BLAST_result) section of the user guide. We performed a BLASTP search using FtsZ sequence from Thermus aquaticus (WP_003048580.1) as a query and a proteic sequence database containing all the proteins encoded by our 5 genomes of Deinococcus-Thermus (DB_Deinococcus_Thermus_protein.faa in test/Protein_database/). The search results have been saved in the default BLAST output format.

![Drawing](img/tuto10.png)

GeneSpy will use the accession numbers to display contexts. These accession numbers are WP_003048580.1, YP_144355.1, WP_011530764.1, …

1.  First, clear the Search windows (Clear) and the selection box (Clear selection)

2.  Click on “from local BLASTP output” in Search window.

3.  A window appears with 3 fields. The aim of this window is to extract accession numbers from BLASTP output file.

![Drawing](img/tuto11.png)

*   First, let us look carefully at the BLASTP output file. Accession number is in first position on each line. Then a space separates the accession number from the rest of the line.
    *   The upstream regular expression has to mean “the begin” : in python the begin is written “^”
    *   The downstream regular expression has to mean “a space and other characters” : in python this is written “\s.+” (“\s” corresponds to any spacing character, “.” corresponds to any character and “+” corresponds to a repetition of the last character 0 to infinite times). For more examples, see section From a local BLASTP result in user guide.

![Drawing](img/tuto12.png)

*   Then, we have to select a threshold of e-value. For example, let us give a “1e-6” threshold. If you let this field empty, the e-value is set to 0.0001.

![Drawing](img/tuto13.png)

*   Finally, click on “Select a file”.

1.  Select “Input_file_local_BLASTP_test.txt”. Target genes appear in Search text box.

2.  Click on “Add to selection”, Target genes appear in Selection box.

3.  Load selection : Contexts are displayed!

![Drawing](img/tuto14.png)

</div>

<div id="from-a-list-of-accession-numbers" class="section level3">

### From a list of accession numbers

Users can also load target genes from a list of accession numbers. We prepared a file containing accession numbers corresponding to FtsZ genes of the 5 Deinococcus-Thermus.

1.  Go to Menu>Search>From accession list file .

2.  Select the file “test/Accession_list.txt”.

3.  Click on “Add to selection”, Target genes appear in Selection box.

4.  Load selection : Contexts are displayed!

</div>

<div id="from-a-genbank-collection" class="section level3">

### From a GenBank collection

Users can also load target genes from a collection of GenBank files (.gb and .gp). We prepared a collection of four files (GenBank and GenPept) corresponding to FtsZ genes of some Deinococcus-Thermus.

1.  Go to Menu>Search>From GenBank collection.

2.  Select the folder “test/GenBank/”.

3.  Click on “Add to selection”, Target genes appear in Selection box.

4.  Load selection : Contexts are displayed!

</div>

</div>

<div id="third-step-interacting-with-the-interface" class="section level2">

## Third step: interacting with the interface

GeneSpy offers the possibility to interact directly with contexts to easily navigate along the genomes.

<div id="genes-information" class="section level3">

### Genes information

First, left-click on any displayed gene, information about the gene should appear in the “Gene information” box, at the bottom of the main window.

![Drawing](img/tuto15.png)

Left-click on this box, it opens a NCBI web page of the protein!

![Drawing](img/tuto16.png)

</div>

<div id="editing-genes-selection" class="section level3">

### Editing genes selection

Right-click on any context, target genes are added to selection!

![Drawing](img/tuto17.png)

Double click on any gene, genes are added to selection!

![Drawing](img/tuto18.png)

So, now clear selection using “Clear selection”, click on some genes with mouse wheel and load selection. Other genes are targeted!

![Drawing](img/tuto19.png)

</div>

</div>

<div id="fourth-step-customizing-the-figure" class="section level2">

## Fourth step: customizing the figure

To customize the figure, go in Menu>Options. This opens the Options window.

![Drawing](img/tuto20.png)

For example, try increasing the windows size, arrow width and decreasing the scale. Then, click “OK” and click on Menu>Refresh. As you can see, the visualized portion of the genome is longer, scale has decreased and arrows are larger!

![Drawing](img/tuto21.png)

![Drawing](img/tuto22.png)

You can also change the mode of coloration.

1.  Go in Menu>Options.

2.  Click on “from annotation file”.

3.  Select “test/Color_file_test.txt”.

The color file is a simple text file containing colors attributed to gene names:

![Drawing](img/tuto23.png)

1.  Click on “OK” and refresh figure.

As you can see, only some genes are colored (FtsA, FtsZ, MurC and hk09).

![Drawing](img/tuto24.png)

This also works for functions, locus tag and accession number!

GeneSpy provides the possibility to load a color file containing identifiers in the GeneSpy format: <Assembly><Accession>:

1.  Go in Menu>Options.

2.  Click on “from identifiers file”.

3.  Select “test/Color_file_test.txt”.

The color file is a simple text file containing colors attributed to gene identifiers:

![Drawing](img/6.png)

1.  Click on “OK” and refresh figure.

</div>

<div id="fifth-step-saving-your-work" class="section level2">

## Fifth step: Saving your work

<div id="saving-your-gene-selection" class="section level3">

### Saving your gene selection

The selection can be easily saved in “Menu>File>Save as…”. You can now open this file in “Menu>File>Load file…”.

</div>

<div id="saving-your-session" class="section level3">

### Saving your session

If you want to keep options with your data, you can save the session in Menu>File>Save session… Choose the name of your file, the extension is “.ses”. Now, close GeneSpy and restart it. Click on Menu>File>Open session… and select the previous .ses file. All parameters and identifiers have been saved!

</div>

</div>

<div id="last-step-exporting-figures" class="section level2">

## Last step: Exporting figures

<div id="image-files" class="section level3">

### Image files

To save the figure, go to Menu>File>Export as…>png. Choose a name of your file. The image has been saved!

</div>

<div id="itol-configuration-file" class="section level3">

### iTOL configuration file

GeneSpy provides the possibility to map genomic context on a phylogeny using iTOL. Here, we will map the genomic context of the FtsZ coding gene on a Deinococcus-Thermus phylogeny based on 16S RNA ( prepared in the 16S_RNA_Deinococcus_thermus.tree file):

![Drawing](img/tuto25.png)

If you compare names in this tree to those of strains list, they are exactly the same! The match is only possible if names are strictly equal.

1.  Reload FtsZ gene coding contexts (for example by searching with keywords).

2.  Go to Menu>File>Export as…>iTOL(<formatted name="">). Choose a name of your file and answer “no”. This gives this file:</formatted>

![Drawing](img/tuto26.png)

1.  Go to iTOL web site ([https://itol.embl.de/](https://itol.embl.de/)) (you will need to log in)

2.  Upload the tree “16S_RNA_Deinococcus_thermus.tree”

3.  Drag and drop the file containing genomic contexts

4.  The genomic context is mapped on the tree!

![Drawing](img/tuto27.png)

</div>

</div>

© Pierre Garcia. Powered by [RMarkdown](http://rmarkdown.rstudio.com/).

</div>

</div>

</div>
