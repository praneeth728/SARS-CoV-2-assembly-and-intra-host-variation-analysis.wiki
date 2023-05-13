After you mapped the reads to the sars cov2 reference genome you need to create a consensus sequence from aligned contigs 
in our case we didn't do any alignment we mapped our pairend reads and generated bam follow the below script to do a consensus sequence

![consensus_script ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/consensu.sh.png)

combine the generated fasta files into single fasta file and load the combined fasta files from USA and India into mega and align by clustalW and save the multple alignment file in ".mega" format and do Molecular Phylogenetic analysis by Maximum Likelihood method and you will see the difference 


![IGV](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/IGV_USA.png)

 ![Mega_maximum_likely_hood](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/new_phlyo_tree.png)

***Discussion:***

The multiple sequence alignment and phylogenetic tree analysis revealed that the reference SARS-CoV-2 genome, sampled in 2020, is more closely related to the genomes of Indian patients, whose samples were collected in May 2020. This observation is supported by the lower number of single nucleotide polymorphisms (SNPs) between the Indian patient samples and the reference SARS-CoV-2 genome. The similarity between the two groups may be attributed to both originating from the same viral strain in 2020. This is further evidenced by the ClustalW(Larkin et al., 2007) alignment, where the first five rows represent the reference SARS-CoV-2 genome and the next four rows represent the Indian samples. It is observed that the nucleotide base "G" is conserved in these rows, while it changes to "T" in the subsequent five rows representing the USA samples, which were collected more recently in 2023.

The phylogenetic tree, constructed using the maximum likelihood approach, also supports this observation. The top clade, which includes the Indian samples and the reference SARS-CoV-2 genome (underlined in red in the phylogenetic tree with file ending (6) because I concatenated at the last in the figure), suggests that the Indian and reference genomes may belong to the same strain. This may explain the lower number of observed mutations when compared to the USA samples in the bottom clade.


In conclusion, our analysis indicates a closer relationship between the reference SARS-CoV-2 genome and the Indian samples, possibly due to their shared strain and temporal proximity. This highlights the importance of continuous monitoring of the SARS-CoV-2 genome to track the emergence of new strains and inform public health measures. Future research should include larger sample sizes, additional geographic locations, and more recent samples to further explore the relationship between viral strains and their potential impact on disease severity, transmission, and vaccine efficacy.
