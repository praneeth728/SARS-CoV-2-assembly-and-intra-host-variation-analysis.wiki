After you mapped the reads to the sars cov2 reference genome you need to create a consensus sequence from aligned contigs 
in our case we didn't do any alignment we mapped our pairend reads and generated bam follow the below script to do a consensus sequence

![consensus_script ](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/consensu.sh.png)

combine the generated fasta files into single fasta file and load the combined fasta files from USA and India into mega and align by clustalW and save the multple alignment file in ".mega" format and do Molecular Phylogenetic analysis by Maximum Likelihood method and you will see the difference 


![IGV](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/IGV_USA.png)

 ![Mega_maximum_likely_hood](https://github.com/praneeth728/SARS-CoV-2-assembly-and-intra-host-variation-analysis/blob/main/wiki_images/new_phlyo_tree.png)