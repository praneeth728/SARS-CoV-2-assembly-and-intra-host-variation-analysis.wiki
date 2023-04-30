After trimming and checking the quality of those reads we can align the reads to human reference genome.
Download the human reference genome (hg38):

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

