# Website Documentation: Creating a new project

Click the **New Project** button at the right side of the logo on the top of the website to start creating a new project. After clicking that button, you'll see a page like the following (the header and the footer removed):

![ADACT: New Project Page](https://i.imgur.com/rPWTh05.png)

### Working with the examples
Before creating a new project, you can try the examples first. The third line (just below the "New Project" title and the red message) contains two buttons namely **Example 1** and **Example 2**. Clicking any one of them will load the respective example (ie. fill out all the necessary fields). You can simply click **Run** to see the results.

## Setting a project name
The next line contains a field called *Project Name* where you can insert a project name so that you can distinguish it later from other projects.

## Fasta file source
There are multiple ways you can insert FASTA files (compliant with [NCBI's FASTA format](http://www.ncbi.nlm.nih.gov/BLAST/fasta.shtml)) for analyzing.
### Upload file
Either a FASTA file (containing multiple FASTA sequences) or a Zip file (containing multiple FASTA files) can be uploaded. However, the size of the Zip file must not cross 100 MB and each sequence must be below 10 MB. Also, only 120 sequences can be processed at a time.
### Accession/GI numbers
Input Accession or GI numbers instead of uploading FASTA files. The Accession or GI numbers should be separated by commas. Also, they can be mixed. The restrictions stated in the previous section are also applied here.
### Input sequence
Directly input protein/nucleotide sequence instead of uploading a file or inserting ACCNs or GI numbers. The restrictions stated above are also applicable for this.

## Using short names
After uploading a file (if you choose to upload file) or pressing the **Analyze** button (in other cases), you'll see something like this if the process was successful:

![Using short names](https://i.imgur.com/DF24pF6.png)

The first column is the unique identifier of each FASTA sequence within the project. The second column is either the header (the information taken from the header section of the FASTA sequence) or a title (fetched from NCBI's database). The third column is called short name. Short name will appear everywhere in the project as it helps you to quickly understand the purpose of a sequence as well as avoid clutter (for instance, when displaying trees).

## Absent Word Type
You can choose between to absent word types.
### MAW
MAW stands for Minimal Absent Word
### RAW
RAW stands for Relative Absent Word

## K-mer Size
You have to specify maximum and minimum k-mer size. Note that k-mer sizes are not checked on the server side. Invalid k-mer sizes may generate invalid phylogenetic trees.
### Min
Minimum k-mer size
### Max
Maximum k-mer size

## Sequence Type
This indicates what type of sequences you are analyzing. When GI/Accession numbers are provided as input, sequence type is generated automatically. In other cases, you'll have to specify it explicitly.

### Nucleotide
Input sequences are nucleotide
### Protein
Input sequences are protein

## Reverse Complement
Reverse complement can be used if necessary. This option is available only when the sequence type is nucleotide.

## Dissimilarity Index
Specify which dissimilarity index to be used. The possible values are:
- GC Content (available for both MAW and RAW)
- Jaccard Distance (only available for MAW)
- Length Weighted Index (available for both MAW and RAW)
- Total Variation Distance (only available for MAW)

More on this topic can be found [here](http://bmcresnotes.biomedcentral.com/articles/10.1186/s13104-016-1972-z).

Finally, you can click on **Run** to see the results.