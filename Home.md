# SARS-CoV-2-assembly-and-intra-host-variation-analysis
SARS-CoV-2 assembly and intra-host variation analysis involves using bioinformatics tools and pipelines to assemble the genome of SARS-CoV-2 and identify differences within the genome between viral samples within a host. This can be useful for studying the evolution and transmission of the virus.
To obtain Illumina and Oxford Nanopore reads for SARS-CoV-2 from the NCBI SRA, you can follow these steps:

- Go to the NCBI SRA website: https://www.ncbi.nlm.nih.gov/sra/

-  In the search bar, type "SARS-CoV-2" and hit enter.

-  You will see a list of SRA accessions that are associated with SARS-CoV-2. You can use the filters on the left-hand side of the page to narrow down your search by selecting the "Platform" filter and choosing "Illumina" or "Oxford Nanopore" as the platform.

-  Once you have selected your desired platform, you can click on the accessions to view the metadata associated with each dataset. The metadata will include information such as the study name, sample type, and sequencing strategy.

- To download the reads, you can use a tool such as SRA Toolkit to retrieve the data in the appropriate format. For Illumina reads, you can use the "fastq-dump" command, and for Oxford Nanopore reads, you can use the "fasterq-dump" command.

For this study I selected five SRA files of Illumina sequncing runs from same samples and different patients to verify this you can look at metadata of NCBI and compare to verify its from different patients you can look at  sample accession number (SAMN) for each SRR file for a robust analysis, it is recommended to include multiple samples from different patients and time points to account for potential variation within and between patients.Below are the SRR id's which i have selected from illumina sequencing runs

| Sample ID   | Geographic location | Host         | Host disease | Host sex | Host age |
|-------------|---------------------|--------------|--------------|----------|----------|
| SRR23969430 | USA: California     | Homo sapiens | COVID-19     | female   | 51       |
| SRR23969429 | USA: Michigan       | Homo sapiens | COVID-19     | female   | 55       |
| SRR23969428 | USA: California     | Homo sapiens | COVID-19     | male     | 52       |
| SRR23969427 | USA: Florida        | Homo sapiens | COVID-19     | male     | 68       |
| SRR23969618 | USA: North Carolina | Homo sapiens | COVID-19     | female   | 25       |

- Download and install SRA toolkit from the below link:
  https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit
- set Prefetch will download to Current Directory when Public User Repository is set  `vdb-config --prefetch-to-cwd`
   - all your sra files be downloaded where you set this path
   - I downloaded the SRR files using this command `prefetch --option-file illumina_srr.txt`


- run `for file in /path/to/directory/*; do
    fasterq-dump --split-files "$file"
done
` as shown for your SRR files
- All my reads are paired end reads you can see this in metadata section from ncbi for example see the link below
https://www.ncbi.nlm.nih.gov/sra/SRX19774217[accn]

To compare the differences in variation from one country to other I also downloaded the fasta files from GISAID (Global Initiative on Sharing All Influenza Data) To download sequence data from GISAID, you need to register for a free account and agree to their terms of data use.

Here's a step-by-step guide to download data from GISAID:

- Go to the GISAID website at https://www.gisaid.org/.
- If you already have an account, click on "Login" at the top right corner and enter your credentials. If you don't have an account, click on "Registration" and follow the instructions to create an account.
- Once logged in, click on "EpiCoV" in the top menu to access the SARS-CoV-2 data.
- Click on the "Search" tab in the EpiCoV interface.
- In the search bar, enter the GISAID ID (example:EPI_ISL_539714) and click the search icon (magnifying glass) or press Enter.
- The search result with the matching GISAID ID will appear below. Click on the checkbox next to the GISAID ID to select it.
- Click on "Download" in the bottom right corner.
- A window will appear with download options. Choose the file format you prefer (FASTA or VCF) and click "Download" to start the download process.

Please note that the use of GISAID data is subject to their data access agreement, which includes crediting data contributors and maintaining data confidentiality. Make sure to follow these guidelines when using GISAID data