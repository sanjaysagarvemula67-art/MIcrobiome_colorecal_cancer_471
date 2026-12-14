# Colorectal Cancer Microbiome Analysis

## Sample: ERR15198471

### Project Overview
This project investigates microbial communities associated with colorectal neoplasia using metagenomic sequencing data.

### Dataset Information
- Database: European Nucleotide Archive (ENA)
- Project accession: PRJEB91658
- Sample/run: ERR15198471
- Data type: Paired-end metagenomic sequencing

### Bioinformatics Workflow
1. FastQC and MultiQC – sequencing quality assessment.
2. Bowtie2 and Samtools – human read removal.
3. Kraken2 – taxonomic classification.
4. metaSPAdes – metagenomic assembly.
5. MAG recovery – 18 MAGs identified.
6. CheckM2 – MAG quality assessment.
7. Bakta – genome annotation.
8. DefenseFinder – bacterial defence system analysis.
9. RStudio – statistical analysis and visualisation.

### Assembly Statistics
- Assembler: SPAdes 4.3.0 (metaSPAdes mode)
- Contig count: 285,125
- Total contig bases: 158,946,633
- Longest contig: 151,151 bp
- Contig N50: 698 bp
- Scaffold count: 282,404
- Scaffold N50: 713 bp

### MAG Quality Assessment
- MAGs assessed: 18
- Mean completeness: 60.725%
- Mean contamination: 5.323889%
- Quality assessment: CheckM2

### Final Outputs
- MAG_Quality_Assessment.png
- MAG_Completeness_Comparison.png
- MAG_Quality_Classification.csv

### Reproducibility
Analysis scripts, software outputs and visualisations are organised within this repository.

### Limitations
MAG quality varies across recovered genomes. Further validation and biological interpretation are required before drawing conclusions about microbial associations with colorectal neoplasia.

### Acknowledgement
This work was undertaken as part of an MSc Bioinformatics research project.

### References
Bankevich et al. (2012). SPAdes: A New Genome Assembly Algorithm and Its Applications to Single-Cell Sequencing. Journal of Computational Biology, 19(5), 455–477.

