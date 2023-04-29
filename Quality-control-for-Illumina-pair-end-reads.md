Quality control the FASTQ files using tools such as FastQC to ensure that the data is of good quality.
- run fastqc command as `fastqc *.fastq -o out-put-directory-path`
- run multiqc command as ` multiqc /input-directory-path -o /out-put-directory`

After running fastqc and multiqc reports on the NCBI SRA datsets we get the general statistics as below
![Before Filtering Multiqc report ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Screenshot%202023-04-28%20115539.png)

The GISAID datset are fasta files so we can not do fastqc and multiqc on the GISAID fasta file 

