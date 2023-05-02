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

And here are the records from India:
 
| Sample ID   | Geographic location | Host         | Host disease | Host sex | Host age |
|-------------|---------------------|--------------|--------------|----------|----------|
| SRR24068853 | India: Kolkata      | Homo sapiens | COVID-19     | male     | 83       |
| SRR24068854 | India: Kolkata      | Homo sapiens | COVID-19     | male     | 43       |
| SRR24068855 | India: Kolkata      | Homo sapiens | COVID-19     | male     | 77       |
| SRR24068856 | India: Kolkata      | Homo sapiens | COVID-19     | male     | 57       |
| SRR24068857 | India: Kolkata      | Homo sapiens | COVID-19     | male     | 49       |

- Download and install SRA toolkit from the below link:
  https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit
  - make sure to download and install the correct SRA toolkit based on your operating system to check which operating system your using `uname -a` 
    and download appropriate Linux if your not sure download ubuntu because it has broader range on Linux distribution
- set Prefetch will download to Current Directory when Public User Repository is set  `vdb-config --prefetch-to-cwd`
- if `vdb-config --prefetch-to-cwd` is not working check for you default cwd for sra toolkit by using command `vdb-config -p`
and replace it with destination directory in case of mine the default working directory is `<root>/student/pkandugula/ncbi/public</root> `
so I replaced it with  `vdb-config -s /student/pkandugula/ncbi/public=/student/pkandugula/courses/bcb5250/sars_cov_2/sra_dir/new_illumina_pair_srr`

   - all your sra files be downloaded where you set this path
   - I downloaded the SRR files using this command `prefetch --option-file illumina_srr.txt`


- run `for file in /path/to/directory/*; do
    fasterq-dump --split-files "$file"
done
` as shown for your SRR files
- All my reads are paired-end reads you can see this in the metadata section from NCBI for example see the link below
https://www.ncbi.nlm.nih.gov/sra/SRX19774217[accn]

After Downloading ex: India SRR files your directory should look something like below

![Downloaded_SRR_files](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/Download_india_srr_files.png)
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

Below are fasta file which are downloaded from GISAID 
| Virus name                       | Accession ID | Collection date | Location                         | Host  | Passage | Specimen                        | Additional host information | Sequencing technology | Assembly method | Comment                                                                           | Comment type | Lineage  | Clade | AA Substitutions                                   |
|----------------------------------|--------------|-----------------|----------------------------------|-------|---------|---------------------------------|-----------------------------|----------------------|----------------|-----------------------------------------------------------------------------------|--------------|---------|-------|----------------------------------------------------|
| hCoV-19/India/TG-GMC-KN318/2020  | EPI_ISL_431102 | 2020-03-11    | Asia / India / Telangana / Hyderabad | Human | Original | Oropharyngeal swab           |                             | Illumina Hiseq        | IGV tool        |                                                                                   |              | B.1     | G     | (NSP12_P323L,Spike_D614G)                         |
| hCoV-19/India/TG-GMC-RK1090/2020 | EPI_ISL_438139 | 2020-03-25    | Asia / India / Telangana / Hyderabad | Human | Original | Oropharyngeal swab           |                             | Illumina Hiseq        | IGV Tool        | Insertion of 1 nucleotide(s) found at refpos 6310 (FRAMESHIFT confirmed by the sumbitter). | info         | B.6     | O     | (NSP12_A97V,NSP3_T1198K,N_P13L,NSP6_L37F)          |
| hCoV-19/India/TG-CCMB-GC42/2020  | EPI_ISL_528819 | 2020-05-30    | Asia / India / Telangana / Hyderabad | Human | Original | Nasopharyngeal and oropharyngeal swab |    | Illumina NovaSeq 6000   | Reference based |                                                                                   |              | B.1.1.326 | GR    | (N_R203K,NSP2_A507V,NS3_L46F,N_G204R,NSP3_S1285F,NSP12_P323L,Spike_D614G) |
| hCoV-19/India/TG-CCMB-GC43/2020  | EPI_ISL_528820 | 2020-05-30    | Asia / India / Telangana / Hyderabad | Human | Original | Nasopharyngeal and oropharyngeal swab |    | Illumina NovaSeq 6000   | Reference based |                                                                                   |              | B.1.1.8   | GR    | (N_R203K,NS3_L46F,N_G204R,Spike_G1251V,NSP3_S1285F,NSP12_P323L,Spike_D614G,Spike_A520S) |
| hCoV-19/India/TG-CCMB-GC9/2020    | EPI_ISL_528822 | 2020-05-23    | Asia / India / Telangana / Hyderabad | Human | Original | Nasopharyngeal and oropharyngeal swab |    | Illumina NovaSeq 6000   | Reference based |                                                                                   |              | B.1.1.306 | GR    | (N_R203K,NSP3_A994D,N_D401Y,N_G204R,NSP12_P323L



