Quality control the FASTQ files using tools such as FastQC to ensure that the data is of good quality.
- run fastqc command as `fastqc *.fastq -o out-put-directory-path`
- run multiqc command as ` multiqc /input-directory-path -o /out-put-directory`

After running fastqc and multiqc reports on the NCBI SRA datsets we get the general statistics as below

For USA
![Before Filtering Multiqc report ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Before_triming_multiqc_report.png)

For India
![India_Multiqc_before_Triming ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/India_Multiqc_before_Triming.png)

The GISAID datset are fasta files so we can not do fastqc and multiqc on the GISAID fasta file

We need to  map reads against the human genome (hg38) and filter out human reads so we nee to first need to download the hg38 reference genome using below 
check for the latest refrence genome available before doing so

`wget ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/GRCh38.primary_assembly.genome.fa.gz`

`gunzip GRCh38.primary_assembly.genome.fa.gz`

![Downloded screen shot for refrence human genome ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/refrence_genome_screen_shot.png)

To trim adapter sequences and low-quality bases from your reads, you can use tools like Trimmomatic (for Illumina reads) or Porechop (for Oxford Nanopore reads) and fastp

If you have conda such as mini conda you can install fastp as below: 

Install via Bioconda
- Make sure you have [Miniconda](https://docs.conda.io/en/latest/miniconda.html) or [Anaconda](https://www.anaconda.com/products/distribution) installed on your system.
- Set up the Bioconda channel:
  - `conda config --add channels defaults`
  - `conda config --add channels bioconda`
  - `conda config --add channels conda-forge`

- Install Fastp using conda:`conda install fastp`
or check the official site :https://github.com/OpenGene/fastp/tree/v0.23.2
![Fastp_installation ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Fastp_installation.png)

After installing fastp I did triming on fastq files and then did fastqc and multiqc on those files below is my general statistcs for trimmed fastq files
![Trimmed_multiqc ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Doing_fastp_on_pair_end_reads.png)
![Trimmed_multiqc ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Trimmed_mutliqc_report.png) 
 
