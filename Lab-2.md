### Data Downloads
1. Download the A. thaliana genome.
```
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```

2. Unzip the genome.
```
gunzip TAIR10_chr_all.fas.gz
```

3. See What the genome looks like.
```
less TAIR10_chr_all.fas
```

4. Count the number of chromosomes.
```
grep -c '>' TAIR10_chr_all.fas
```

5. Download the Protein Sequences.
```
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
grep -c '>' Araport11_pep_20220914
```

### Introduction to Blast.
6. Loading the program "Blast"
```
spack list blast
spack load blast-plus
```

Download the Zebrafish protein sequences.
```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gunzip zebrafish.1.protein.faa.gz
```

7. Make database for blast.
```
makeblastdb -in zebrafish.1.protein.faa -dbtype prot
```

8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.
```
ln -s ../Commandline_Lab/mgProteome.fasta .
blastp -query mgProteome.fasta -db zebrafish.1.protein.faa -out zebra_vs_mg.txt
```

9. Discuss the results.
```
Check!
```

10. Run the same commands using program "Diamond".
```
spack load diamond@2.0.15%gcc@8.4.1
diamond --query TAIR10_chr_all.fas --db zebrafish.1.protein.faa --out -f 6

```
