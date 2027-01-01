# Comparative Analysis of Antimicrobial Resistance-Associated Determinants in *Escherichia coli* Genomes

## 1. PROJECT OVERVIEW

This project focuses on the comparative computational analysis of antimicrobial resistance (AMR)-associated determinants across ten selected Escherichia coli genome assemblies.

Genome assembly quality was assessed using QUAST, followed by antimicrobial resistance determinant screening using the Comprehensive Antibiotic Resistance Database (CARD) and its Resistance Gene Identifier (RGI) tool.

The resulting annotations were curated and analysed to investigate the distribution of AMR-associated entries across the selected strains.

This project was undertaken as an independent bioinformatics learning project to develop practical experience in comparative genomics, antimicrobial resistance analysis and biological data visualisation.

## 2. AIM

To comparatively analyse antimicrobial resistance-associated determinants across ten selected Escherichia coli genome assemblies using established bioinformatics tools and databases.

### OBJECTIVES

1. To collect and organise ten selected E. coli genome assemblies from the NCBI RefSeq database.

2. To assess genome assembly quality using QUAST.

3. To identify potential AMR-associated determinants using CARD-RGI.

4. To examine RGI detection categories and model types.

5. To construct a presence/absence matrix to compare CARD-associated entries across the ten strains.

6. To analyse the distribution of resistance mechanisms, antibiotic drug classes and AMR gene families.

7. To visualise and interpret the comparative findings using Python.

## 3. DATASET AND GENOME SELECTION

Ten Escherichia coli genome assemblies were obtained from the NCBI RefSeq database.

Each assembly was identified using its unique RefSeq accession number. The genome sequences were downloaded in FASTA format and organised for subsequent quality assessment and antimicrobial resistance analysis.

### Selected Genome Assemblies

| PROJECT ID | STRAIN ID | Refseq ACCESSION |
| --- | --- | --- |
| ECO1 | 48 | GCF_053078305.1 |
| ECO2 | 97-3250 | GCF_048568945.1 |
| ECO3 | 10-253 | GCF_048571565.1 |
| ECO4 | 00-3230 | GCF_048571645.1 |
| ECO5 | 2003-3014 | GCF_024300685.1 |
| ECO6 | 96-1414P | GCF_048568955.1 |
| ECO7 | 10153 | GCF_027925825.1 |
| ECO8 | 12089 | GCF_040571355.1 |
| ECO9 | 07-3722 | GCF_048571525.1 |
| ECO10 | EH2252 | GCF_027925745.1 |

## 4. GENOME ASSEMBLY QUALITY ASSESSMENT USING QUAST

**Tools Used** QUAST (Quality Assessment Tool for Genome Assemblies) was used to evaluate the quality and characteristics of the ten selected E. coli genome assemblies.

**Parameters Evaluated** The following assembly statistics were examined:

Total genome length: Total number of nucleotide base pairs in the assembly.

GC content: Percentage of guanine (G) and cytosine (C) bases in the genome.

Number of contigs: Number of assembled DNA sequence fragments.

N50: Length of the contig at which 50% of the total assembly length is contained in contigs of that length or longer.

L50: Minimum number of largest contigs required to cover at least 50% of the total assembly length.

Largest contig: Length of the longest assembled sequence.

**Purpose** The quality assessment provided an overview of the genome assembly characteristics before conducting downstream antimicrobial resistance analysis.

The QUAST output was retained for documentation and comparative evaluation of the selected genome assemblies.

## 5. ANTIMICROBIAL RESISTANCE ANALYSIS USING CARD-RGI

**Database and Tool** Antimicrobial resistance-associated determinants were identified using the Comprehensive Antibiotic Resistance Database (CARD) and its Resistance Gene Identifier (RGI) tool.

CARD: A curated database containing information about antimicrobial resistance determinants, associated proteins, mutations and resistance mechanisms.

RGI: A bioinformatics tool that analyses genomic sequences or predicted proteins against CARD models to identify potential antimicrobial resistance-associated determinants.

**Analysis Procedure** The ten E. coli genome assemblies were submitted to the RGI tool through the Galaxy bioinformatics platform.

The analysis was performed using CARD version 4.0.1 with the following settings:

Input: Nucleotide contig sequences

Gene prediction: Prodigal

Alignment: BLAST

Database: CARD

Analysis: All available RGI model types

The resulting RGI output files were downloaded in TSV format for further processing and comparative analysis.

**RGI Detection Results** The analysis generated a total of 548 RGI records across the ten genome assemblies.

These records included detections from three model types:

1. Protein Homolog Model

2. Protein Overexpression Model

3. Protein Variant Model

![RGI Model Type Distribution](figures/RGI_Model_Type_Distribution.png)

The RGI output also provided detection categories, resistance-associated annotations, drug classes, resistance mechanisms and AMR gene family information.

**Interpretation of RGI Results** RGI predictions represent computational matches against CARD resistance models. These annotations may include acquired resistance genes, intrinsic resistance-associated determinants, regulatory proteins and resistance-associated mutations.

Therefore, RGI detections should not automatically be interpreted as experimentally confirmed antimicrobial resistance.

## 6. DATA CURATION AND COMPARATIVE ANALYSIS

**Processing of RGI Output Files** The TSV output files generated by RGI for all ten genome assemblies were imported into Python using the Pandas library in Google Colab.

The outputs were combined and examined to summarise the detected CARD-associated entries and their distribution across the selected strains.

**Duplicate Record Identification** A total of 548 RGI records were obtained from the ten genome assemblies.

During data inspection, one additional record with a repeated Best_Hit_ARO annotation was identified in each strain. Thus, ten additional records were duplicates at the annotation level.

After accounting for these repeated records, 538 records remained. However, this does not represent the number of unique entries across all strains.

**Identification of Unique CARD-Associated Entries** The Best_Hit_ARO field was used to identify distinct CARD-associated annotations. A total of 62 unique entries were identified across the ten genome assemblies.

**Comparative Presence/Absence Analysis** A binary presence/absence matrix was constructed to compare the distribution of the 62 unique entries across the ten strains.

Each entry was represented as:

- 1: Entry detected in the strain.

- 0: Entry not detected in the strain.

![AMR Gene Presence Absence Heatmap](figures/AMR_Gene_Presence_Absence_Heatmap.png)

Based on their distribution, the 62 entries were classified into three groups:

| DISTRIBUTION CATEGORY | NUMBER OF ENTRIES |
| --- | --- |
| Shared across all 10 strains | 50 |
| Detected in 2-9 strains | 7 |
| Strain-specific (detected in only 1 strain) | 5 |
| Total | 62 |

![AMR Gene Diversity Across Strains](figures/AMR_Gene_Diversity_Across_Strains.png)

This comparative analysis helped identify commonly detected, intermediate-frequency and strain-specific CARD-associated annotations.

## 7. STATISTICAL ANALYSIS AND DATA VISUALISATION

Python was used in Google Colab to process, summarise and visualise the curated RGI results. The Pandas and Matplotlib libraries were used for data handling and graphical representation.

**RGI Detection Categories** The 548 RGI records were classified according to their detection cut-off categories.

| DETECTION CATEGORY | NO. OF RECORDS |
| --- | --- |
| Perfect | 142 |
| Strict | 406 |
| Total | 548 |

![RGI Cutoff Distribution](figures/RGI_Cutoff_Distribution.png)

**Distribution of RGI Model Types** Three RGI model types were identified:

| MODEL TYPE | NO. OF RECORDS |
| --- | --- |
| Protein Homolog model | 466 |
| Protein overexpression model | 51 |
| Protein Variant | 31 |
| Total | 548 |

### Distribution of Resistance- Associated Annotations

The RGI results were further summarised according to:

Antibiotic drug classes: 25 distinct categories.

Resistance mechanisms: 7 distinct categories.

AMR gene families: 22 distinct families.

![AMR Gene Family Distribution](figures/AMR_Gene_Family_Distribution.png)

![Resistance Mechanism Distribution](figures/Resistance_Mechanism_Distribution.png)

![Perfect vs Strict RGI Hits](figures/Perfect_vs_Strict_RGI_Hits.png)

![Antibiotic Class Distribution](figures/Antibiotic_Class_Distribution.png)

These summaries provided an overview of the types of resistance-associated annotations identified across the selected genomes.

**Comparative Visualisation** The following figures were generated to represent the findings:

1. AMR-associated entry presence/absence heatmap.

2. Distribution of unique CARD-associated entries across strains.

3. Antibiotic drug class distribution.

4. Resistance mechanism distribution.

5. Perfect versus Strict RGI detection counts across strains.

6. RGI model type distribution.

7. RGI detection cut-off distribution.
8. AMR gene family distribution.

## 8. DISCUSSION

The comparative analysis of ten Escherichia coli genome assemblies revealed a diverse set of CARD-associated antimicrobial resistance annotations.

A total of 548 RGI records were obtained, representing 62 unique CARD-associated entries across the selected strains.

Among these entries, 50 were detected across all ten strains, suggesting a high degree of sharing of these annotations within the analysed dataset. Seven entries showed intermediate distribution, occurring in two to nine strains, while five were detected in only one strain.

The presence of commonly detected entries indicates similarities in the computationally predicted resistance-associated profiles of the selected genomes. Meanwhile, the intermediate-frequency and strain-specific entries highlight differences between individual strains.

The analysis also identified three RGI model types, along with multiple resistance mechanisms, antibiotic drug classes and AMR gene families.

Overall, the study demonstrates how comparative genomics and database-driven bioinformatics tools can be used to investigate the distribution of antimicrobial resistance-associated determinants across bacterial genomes.

## 9. LIMITATIONS

1. The study was based on computational analysis of publicly available genome assemblies and did not include laboratory-based antimicrobial susceptibility testing.

2. RGI detections represent matches against CARD resistance models and do not independently confirm phenotypic antimicrobial resistance.

3. The analysis was restricted to ten selected E. coli genome assemblies. Therefore, the findings cannot be generalised to the entire E. coli population.

4. The presence/absence matrix was based on unique Best_Hit_ARO annotations. Different ORF records associated with the same annotation were represented as a single entry within each strain.

5. Genome assembly quality statistics provide information about assembly characteristics but do not independently establish the accuracy of every genomic region.

6. The interpretation of resistance-associated annotations depends on the CARD database version and the models available at the time of analysis.
