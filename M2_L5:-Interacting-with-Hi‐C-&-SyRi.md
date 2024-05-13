# Interacting with Hi-C & SyRi

1. First, we made a new directory.
```
mkdir Syri
cd Syri
```

2. Then, we linked the fasta files into the current directory.
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/*.fa .
```

3. Next, we used minimap2 to align the two fasta sequences
```
spack load minimap2
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
```

4. To save on storage, we then convert SAM to BAM.
```
spack load /r67sol
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm *sam
```

5. We made a make a text file to name our fasta inputs for SyRI.
```
nano genomes.txt
```
```
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```

6. Next, we used a container to run SyRI on our bam file.
```
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
```

7. Finally, we created the synteny plots with plotsr.
* Conda environment instructions, if needed:
```
#Install plotsr with conda
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr
```

```
nano run_plotsr.sh
```
#Run Plotsr
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300
```
```
bash run_plotsr.sh
```
