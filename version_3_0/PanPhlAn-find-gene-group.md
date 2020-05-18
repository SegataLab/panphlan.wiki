`panphlan_find_gene_grp.py` analyses the presence-absence matrix obtained using `panphlan_profiling.py`. It looks for group of genes with similar pattern of presence-absence fingerprint and generate an empirical p-value assessing whether or not gene can be considered close together oin the reference genomes contigs.


**Example:**  
`./panphlan_find_gene_grp.py -i result_gene_presence_absence.tsv  -o gene_groups.tsv -p pangenome_file.tsv --out_plot heatmap.png`  


## Input

* `-i` or `--i_matrix` path to the presence/absence matrix, result from `panphlan_profiling.py`
* `--pangenome` Path to the pangenome file


## Output

* `-o` or `--output` tsv file listing genes cluster, size, composition
* `--out_plot` Heatmap visualization of the presence/absence matrix


## Help
```
usage: panphlan_find_gene_grp.py [-h] [-i I_MATRIX] [-o OUTPUT] [-c CUT_TOP]
                                 [--out_plot OUT_PLOT] [-p PANGENOME]
                                 [--optics_xi OPTICS_XI] [-a]
                                 [--empirical EMPIRICAL] [-v]

optional arguments:
  -h, --help            show this help message and exit
  -i I_MATRIX, --i_matrix I_MATRIX
                        Path to presence/absence matrix
  -o OUTPUT, --output OUTPUT
                        Path to ouput file with genes groups
  -c CUT_TOP, --cut_top CUT_TOP
                        Amount of rows to remove based on top and bottom row
                        sums. Default 0.01
  --out_plot OUT_PLOT   Path to heatmap plot output.
  -p PANGENOME, --pangenome PANGENOME
                        Path to pangenome file.
  --optics_xi OPTICS_XI
                        Xi parameter for OPTICS clustering
  -a, --analysis        Should gene groups be analyzed?
  --empirical EMPIRICAL
                        How many ramdom sample in empirical pvalue generation
                        ? Default 500
  -v, --verbose         Show progress information

```
---
