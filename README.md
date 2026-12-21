# Meg3_isoform_support_long_neuronal_transcript_maturation
## This repository includes the scripts for data processing of the Meg3-MN1 project
* *Guan-Lin Huang*, et al
* Manuscript is under revision in PLOS Genetics
* Any suggestions or questions for the scripts, please feel free to file issues in this repository or contact [Ji-Dung Luo](mailto://adamjdluo@as.edu.tw).

## Data sets and files
* ChIRP-seq: [GSE2782654](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE272654)
* bulk RNA-seq: [GSE316087](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE316087)
* tables and reports available on **Zenodo** [DOI: 10.5281/zenodo.25472234](https://zenodo.org/records/25472234)

## Contents
* [**ChIRP_Peak_processing.Rmd**](https://github.com/JACOB-Sinica/Meg3_in_longNeuronal_Tx_maturation/blob/9ddf09e11a9582521428219034d9722eed9a4159/ChIRP_Peak_processing.Rmd):ChIRP-seq data processing, peak identification, and annotation
* [**Meg3_target_mm10_Ensembl_v102.Rmd**](https://github.com/JACOB-Sinica/Meg3_in_longNeuronal_Tx_maturation/blob/9ddf09e11a9582521428219034d9722eed9a4159/Meg3_target_mm10_Ensembl_v102.Rmd): The characteristics, gene length, exons, exons per transcripts, distance to next genes, of ChIRP-seq occupied or nascent genes.
* [**shuffle_motif_revised_suppTable_S3_reshuffle.Rmd**](https://github.com/JACOB-Sinica/Meg3_in_longNeuronal_Tx_maturation/blob/9ddf09e11a9582521428219034d9722eed9a4159/shuffle_motif_revised_suppTable_S3_reShuffle.Rmd): Make dinucleotide shuffling of the Meg3-enriched motif. Randomly select ruffled motifs and evaluate the differences between original motif and the distributions of shuffled motifs.
* [**asEvent_rMATS_spinalCord.Rmd**](https://github.com/JACOB-Sinica/Meg3_in_longNeuronal_Tx_maturation/blob/9ddf09e11a9582521428219034d9722eed9a4159/asEvent_rMATS_spinalCord.Rmd): Process bulk RNA-seq and identify alternative splicing events by rMATS for mouse spinal cord
* [**revised_asEvent_tarMeg3_fig6.Rmd**](https://github.com/JACOB-Sinica/Meg3_in_longNeuronal_Tx_maturation/blob/9ddf09e11a9582521428219034d9722eed9a4159/revised_asEvent_tarMeg3_fig6.Rmd): Select and plot alternative splicing events with *|delta_incLvl| >= 0.1* and *FDR < 0.05*

---
**The Jun-An Chen Lab, Institute of Molecular Biology, Academia Sinica, Taipei, Taiwan**
