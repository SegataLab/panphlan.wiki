## Pangenome-based Phylogenomic Analysis

PanPhlAn is a strain-level metagenomic profiling tool for identifying the gene composition of individual strains in metagenomic samples. PanPhlAn’s ability for strain-tracking and functional analysis of unknown pathogens makes it an efficient tool for culture-free infectious outbreak epidemiology and microbial population studies.

* [Download the PanPhlAn software](#download-the-panphlan-software)
* [The PanPhlAn steps](#the-panphlan-steps)
* [Applications and examples](#applications-and-examples)
* [Version history](#version-history)

For a detailed tutorial with a small example dataset, see [Tutorial](https://github.com/SegataLab/panphlan_3_dev/wiki/Tutorial). 
For help, use the [bioBakery help forum](https://forum.biobakery.org/).

The PanPhlAn software team: [Léonard Dubois](https://www.linkedin.com/in/leonard-dubois/), [Matthias Scholz](http://www.matthias-scholz.de/) (algorithm design), [Moreno Zolfo](https://www.researchgate.net/profile/Moreno_Zolfo) ([Roary import](https://github.com/SegataLab/panphlan/blob/master/tools/roary2panphlan.py)), [Thomas Tolio](https://www.linkedin.com/in/thomastolio) (programmer),  and [Nicola Segata](http://segatalab.cibio.unitn.it/) (principal investigator).  


> [Matthias Scholz](http://www.matthias-scholz.de/publications.html)\*, Doyle V. Ward\*, Edoardo  Pasolli\*, Thomas Tolio, Moreno Zolfo, Francesco Asnicar, Duy Tin Truong, Adrian Tett, Ardythe L. Morrow, and Nicola Segata (\* Equal contribution)
**[Strain-level microbial epidemiology and population genomics from shotgun metagenomics](https://www.nature.com/articles/nmeth.3802)**
*Nature Methods*, 13, 435–438, 2016.

***

## Download the PanPhlAn software 

PanPhlAn can be easily installed using `pip`

```
pip install panphlan
```

Otherwise, for a custom installation, one can retrieve the source code by cloning the GitHub repository

```
git clone https://github.com/SegataLab/panphlan.git
```

PanPhlAn runs under Ubuntu/Linux and requires the following software tools to be installed on your system:

* [Python](https://www.python.org/) version 3
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [samtools](http://www.htslib.org/download/)

Add the paths of your installed tools to your `.bashrc` file
```
export PATH=/your/path/to/samtools/:$PATH
export PATH=/your/path/to/bowtie2/bowtie2-2.1.0/:$PATH
export BT2_HOME=/your/path/to/bowtie2/bowtie2-2.1.0/
```


## The PanPhlAn steps 

1. [Download pangenome](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-download-pangenome)
   Download the files needed for mapping
   `panphlan_download_pangenome.py -i Species_name`
  
2. [PanPhlAn mapping](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-mapping)  
   Map each metagenomic sample against the species database.
   Example: screen for *E. coli* pangenome genes in sample01 and sample02 (ecoli16 database)  
   ```
   panphlan_map.py -p Eubacterium_rectale/Eubacterium_rectale_pangenome.tsv \
                   --indexes Eubacterium_rectale/Eubacterium_rectale \    
                   -i sample01.fastq \
                   -o map_results/sample01_erectale.csv
                   
   panphlan_map.py -p Eubacterium_rectale/Eubacterium_rectale_pangenome.tsv \
                   --indexes Eubacterium_rectale/Eubacterium_rectale \    
                   -i sample02.fastq \
                   -o map_results/sample02_erectale.csv                   
    ``` 
 
3. [PanPhlAn profiling](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-profiling)  
   Merge and process the mapping results for getting the final gene-family presence/absence profile matrix  
   `./panphlan_profile.py -c ecoli16 -i map_results/ --o_dna result_gene_presence_absence.csv`  


4. [PanPlhAn fing gene groups](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-find-gene-group)  
   Provide visualization for the presence/absence matrix and analyze groups of genes.  
   `./panphlan_find_gene_grp.py -i result_gene_presence_absence.tsv  -o gene_groups.tsv -p pangenome_file.tsv --out_plot heatmap.png`  


## Applications and examples

Based on shotgun metagenomic samples, PanPhlAn enables:

* **strain identification and characterization** of unknown strains in metagenomic samples. The gene set of strains present in samples is detected by screening for all potential genes from the species pangenome.
* **outbreak monitoring:** pathogen detection and characterization, see [_E. coli_ example](#examples) below.
* **population genomics:** exploring the diversity of a species based on detected strains in hundreds of samples, see [_E. rectale_ and _A. muciniphila_ examples](#examples) below.
* **strain tracking:** detecting identical gene content profiles of strains in different samples
* **functional analysis:** based on detected strain-specific genes, the gene sequences can be used for functional investigations using KEGG or other similar databases.

### Examples

#### Characterization of the German 2011 *E. coli* outbreak strain 
![German 2011 E. coli outbreak](http://www.matthias-scholz.de/panphlan-German-E-coli-outbreak-2011.png "German 2011 E. coli outbreak")

PanPhlAn profiling of the German outbreak metagenomes using a reference database in which the target outbreak genome is missing. **(a)** Hierarchical clustering. The heatmap displays presence/absence gene-family profiles of 110 reference strains (bright colored columns) and of 12 metagenomically detected strains (darker columns). Most outbreak samples cluster together due to almost identical profiles (right), with four samples (left) showing different profiles due to the presence of additional dominant *E. coli* strains overlying the target outbreak strain. **(b)** Functional analysis of outbreak-specific gene-families (Fisher exact test) confirmed that the outbreak strain is a combination of a EAEC pathogen (pAA plasmid) with acquired Shiga toxin and antibiotic resistance genes, complemented with a set of enriched virulence-related functions and pathway modules.


#### Exploring the populations of *Eubacterium rectale* and *Akkermansia muciniphila* 
![PanPhlAn E. rectale A. muciniphila](http://www.matthias-scholz.de/panphlan-E-rectale-A-muciniphila.png "PanPhlAn E. rectale A. muciniphila")

Large-scale population genomics study of *E. rectale* and *A. muciniphila*. Based on 1830 metagenomic samples from 8 cohorts, PanPhlAn reveals the subspecies structure even when only few species reference genomes are available. **(a)** Based on only one reference genome, *E. rectale* strains can be resolved into three geographically distinct clades. Clade A is related to samples of the two Chinese cohorts (bright and dark green dots). **(b)** Based on two available reference genomes, PanPhlAn shows a clear cluster structure of *A. muciniphila* strains, suggesting that the species can be distinguished into six functionally distinct clades A-F.

## Version history

### Version 3.0 (May 2020)
* Database of pangenomes added. Script for easy download : `panphlan_download_pangenome.py`. The database contains more than 3,000 species pangenomes, gene locations, and bowtie2 indexes
* Add script `panphlan_find_gene_grp.py` for finding potential mobile elements using the presence/absence matrix built


### Version 1.3 (November 2019)
* Designed to work with Python 3; Python 2.7 compatibility is not guaranteed.
* Major changes in `panphlan_pangenome_generation.py`. It now works using [ChocoPhlan](https://github.com/SegataLab/chocophlan) and only generates bowtie2 indexes
*   `panphlan_old_pangenome_generation.py` works as in the previous version. For custom database generation using usearch
* `panphlan_profile.py` add arguments to map genes ID to functionnal annotation data

### Version 1.2.4 (March 2018) 
*  `panphlan_pangenome_generation.py` Roary clustering is accepted as input for database generation
   (instead of usearch7 clustering)

### Version 1.2.3 (September 2017) 
*  `panphlan_pangenome_generation.py` gff gene-annotation files are accepted as input for database generation
   (instead ffn gene sequence input)

### Version 1.2 (February 2016) 
*  Stable release published together with the PanPhlAn paper in *Nature Methods* (March 2016)

### Version 1.1 (July 2015) 
* `panphlan_pangenome_generation.py` gene-names are no more restricted to NCBI coding
* `panphlan_profile.py` set 2X as default min coverage threshold of a strain in sample

### Version 1.0 (May 2015)
* First release of PanPhlAn as used for the analysis in the PanPhlAn paper
