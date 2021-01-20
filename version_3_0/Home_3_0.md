# Pangenome-based Phylogenomic Analysis

PanPhlAn is a strain-level metagenomic profiling tool for identifying the gene composition of individual strains in metagenomic samples. PanPhlAn’s ability for strain-tracking and functional analysis of unknown pathogens makes it an efficient tool for culture-free infectious outbreak epidemiology and microbial population studies.

* [Download the PanPhlAn software](#download-the-panphlan-software)
* [The PanPhlAn steps](#the-panphlan-steps)
* [Applications and examples](#applications-and-examples)
* [Version history](#version-history)

For a detailed tutorial with a small example dataset, see [Tutorial](https://github.com/SegataLab/panphlan_3_dev/wiki/Tutorial).
For help, use the [bioBakery help forum](https://forum.biobakery.org/).

The PanPhlAn software team: [Léonard Dubois](https://www.linkedin.com/in/leonard-dubois/), [Matthias Scholz](http://www.matthias-scholz.de/) (algorithm design), [Moreno Zolfo](https://www.researchgate.net/profile/Moreno_Zolfo), [Thomas Tolio](https://www.linkedin.com/in/thomastolio) (programmer),  and [Nicola Segata](http://segatalab.cibio.unitn.it/) (principal investigator).  



If you use PanPhlAn 3, please cite:

> **[Integrating taxonomic, functional, and strain-level profiling of diverse microbial communities with bioBakery 3](https://www.biorxiv.org/content/10.1101/2020.11.19.388223v1)** *Francesco Beghini, Lauren J McIver, Aitor Blanco-Miguez, Leonard Dubois, Francesco Asnicar, Sagun Maharjan, Ana Mailyan, Andrew Maltez Thomas, Paolo Manghi, Mireia Valles-Colomer, George Weingart, Yancong Zhang, Moreno Zolfo, Curtis Huttenhower, Eric A Franzosa, Nicola Segata*. bioRxiv preprint (2020)

***

## Download the PanPhlAn software

<<<<<<< HEAD
PanPhlAn can be manually installed by downloading the GitHub repository
=======
PanPhlAn can be easily installed using `pip`

```
pip install panphlan
```

Otherwise, for a custom installation, one can retrieve the source code by cloning the GitHub repository

>>>>>>> 5d1e687048f2ec27f54b37851af4eab61b416326
```
git clone https://github.com/SegataLab/panphlan.git
```

or retrieved using `pip`

```
pip install panphlan
```

or BioConda
```
conda install -c bioconda panphlan
```

PanPhlAn runs under Ubuntu/Linux and requires the following software tools to be installed on your system :

* [Python 3](https://www.python.org/) (version 3.8+ is recommended) including packages :
    * numpy
    * scipy
    * pandas
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) (version 2.4 is recommended)
* [samtools](http://www.htslib.org/download/) (version 1.11 is recommended)


<<<<<<< HEAD

## The PanPhlAn steps

1. [Download pangenome](https://github.com/SegataLab/panphlan_3_dev/wiki/PanPhlAn-download-pangenome)  
   Download the files needed for mapping  
   ```
   panphlan_download_pangenome.py -i Eubacterium_rectale`
   ```

2. [PanPhlAn mapping](https://github.com/SegataLab/panphlan_3_dev/wiki/PanPhlAn-mapping)  
=======
1. [Download pangenome](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-download-pangenome)
   Download the files needed for mapping
   `panphlan_download_pangenome.py -i Species_name`
  
2. [PanPhlAn mapping](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-mapping)  
>>>>>>> 5d1e687048f2ec27f54b37851af4eab61b416326
   Map each metagenomic sample against the species database.
   Example: screen for *E. rectale* pangenome genes in sample01 and sample02
   ```
   panphlan_map.py -p Eubacterium_rectale/Eubacterium_rectale_pangenome.tsv \
                   --indexes Eubacterium_rectale/Eubacterium_rectale \    
                   -i sample01.fastq \
                   -o map_results/sample01_erectale.csv

   panphlan_map.py -p Eubacterium_rectale/Eubacterium_rectale_pangenome.tsv \
                   --indexes Eubacterium_rectale/Eubacterium_rectale \    
                   -i sample02.fastq \
                   -o map_results/sample02_erectale.csv                   
<<<<<<< HEAD
    ```
=======
    ``` 
 
3. [PanPhlAn profiling](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-profiling)  
   Merge and process the mapping results for getting the final gene-family presence/absence profile matrix  
   `./panphlan_profile.py -c ecoli16 -i map_results/ --o_dna result_gene_presence_absence.csv`  


4. [PanPlhAn fing gene groups](https://github.com/SegataLab/panphlan/wiki/PanPhlAn-find-gene-group)  
   Provide visualization for the presence/absence matrix and analyze groups of genes.  
   `./panphlan_find_gene_grp.py -i result_gene_presence_absence.tsv  -o gene_groups.tsv -p pangenome_file.tsv --out_plot heatmap.png`  


## Applications and examples

Based on shotgun metagenomic samples, PanPhlAn enables:
>>>>>>> 5d1e687048f2ec27f54b37851af4eab61b416326

3. [PanPhlAn profiling](https://github.com/SegataLab/panphlan_3_dev/wiki/PanPhlAn-profiling)  
   Merge and process the mapping results to generate the final gene-family presence/absence profile matrix  
   ```
   panphlan_profile.py  -i map_results/ \
                        -p Eubacterium_rectale/Eubacterium_rectale_pangenome.tsv \
                        --o_dna result_gene_presence_absence.tsv
    ```
