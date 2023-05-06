After mapping with SARS-CoV-2 refrence genome you will get SAM files and convert them to BAM files in order to proceed with variation analysis below is the script to run variation analysis and get a following for example:

- Sorted BAM files (e.g., SRR23969427_sorted.bam)
- BAM index files (e.g., SRR23969427_sorted.bam.bai)
- BCF files (e.g., SRR23969427.bcf)
- VCF files (e.g., SRR23969427.vcf)

script as follows:

` #!/bin/bash

# Set the reference SARS-CoV-2 genome and filtered reads directories
REF_DIR="/student/pkandugula/courses/bcb5250/sars_cov_2/sra_dir/Refrence_SARS_COV2"
FILTERED_READS_DIR="/student/pkandugula/courses/bcb5250/sars_cov_2/sra_dir/new_illumina_pair_srr/Pairend_srr/filtered_with_Humanrefgenom/MaP_sarS_cov2"

# Set the number of threads to use
num_threads=$(nproc)

# Iterate over the SARS-CoV-2 mapped BAM files
for file in "${FILTERED_READS_DIR}"/*_SARS-CoV-2_mapped_reads.bam; do
    base_name=$(basename "$file" _SARS-CoV-2_mapped_reads.bam)

    # Sort and index the BAM file
    samtools sort -o "${base_name}_sorted.bam" -@ "$num_threads" "${file}"
    samtools index "${base_name}_sorted.bam"

    # Calculate genotype likelihoods using SAMtools mpileup
    samtools mpileup -g -f "${REF_DIR}/EPI_ISL_402124.fasta" "${base_name}_sorted.bam" -o "${base_name}.bcf"

    # Call SNPs using bcftools
    bcftools call -c -v -o "${base_name}.vcf" "${base_name}.bcf"


done

echo "All steps complete." `
