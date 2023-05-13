After trimming and checking the quality of those reads we can align the reads to human reference genome.
Download the human reference genome (hg38):Below is the general work flow
![Allignment_flowchart](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/flowchart1024_1.jpg)

You can download the human reference genome (GRCh38) from the following sources:

- GRC (Genome Reference Consortium) website: [ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/GRCh38.primary_assembly.genome.fa.gz](javascript:void(0))

- UCSC Genome Browser: http://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz

Download and decompress the FASTA file with the following commands:
`wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/GRCh38.primary_assembly.genome.fa.gz`

`gunzip GRCh38.primary_assembly.genome.fa.gz`

Install required tools:
- BWA: https://github.com/lh3/bwa
- Samtools: http://www.htslib.org/download/
- Minimap2: https://github.com/lh3/minimap2

you can install BWA using the Bioconda channel. Here's how:

Ensure that you have the necessary channels added to your Conda configuration. You can add the channels by running:
`conda config --add channels defaults`

`conda config --add channels bioconda`

`conda config --add channels conda-forge`

Install BWA using Conda:

`conda install bwa`
![Installation_Bwa](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/bwa_installation.png) 

After installing bwa do the following steps to filtered out the reads that map to the human refrence genome
 - Iterate over the trimmed paired-end reads
 - Run BWA-MEM to map reads
 - Filter out reads that map to hg38
 - Convert the filtered reads back to FASTQ format
Below is the screenshot for the script which can be used to execute the above
![filter_human_reads.sh](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/filter_human_reads.sh.png) 
Check for the quality again using fastqc and multiqc on filtered fastq files
 ![filter_multiqc_report](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Filtered_multiqc_report.png)
keep the above aside for now so now we can continue with GISAID data
- download the reference genome of the sars covid2 virus from GISAID
- build the index file for the reference genome of SARS COVID fasta file as below
  - `bwa index EPI_ISL_402124.fasta`
![Indexing_SARS_covid_Refrence_Genome](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Indexing_SARS_covid_Refrence_Genome.png)
keep the reads that map to the SARS-CoV-2 reference genome. follow the below script screen shot to do so
![Map_filtered_reads_against_sars_cov2](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Maping_filtered_reads_against_SARS_COV_2.png)
I did fastqc and multiqc to check any difference after maping and filetering with sar cov refrence genome
![Map_multiqc_report](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Map_multiqc_report.png)
India results:
![Map_multiqc_report](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/India_Multiqc_after_maping.png)

