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

10. Run the same commands using the program "Diamond".
```
nano run_diamond.sh
```
```
# Load diamond
spack load diamond@2.0.15%gcc@8.4.1

# Make database
diamond makedb --in zebrafish.1.protein.faa --db zebrafish.1.protein.db

# Run diamond & output a tsv file.
diamond \
        blastp \
        --db zebrafish.1.protein.db.dmnd \
        --query Araport11_pep_20220914 \
        --out arabidopsis_2_zebrafish.txt \
        --threads 50
```
```
bash run_diamond.sh
```

10b. This yields an error:
```
Error: Error reading input stream at line 333236: Invalid character ( ) in sequence
```

10c. I fixed this by looking at the error line with head piped into tail. Then, I grepped for the offending sequence to ensure there was only one copy. Finally, I used cat to print the new file (corrected with sed) into a new file.
```
head -n 333236 Araport11_pep_20220914 | tail -n 1
```
```
grep 'MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNL NFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG' Araport11_pep_20220914
```
* Looks like there's only one instance of the error.

10d. Then I fixed the file with a quick sed script.
```
nano fixfile.sh
```
```
in=$(echo MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNL NFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG)
out=$(echo MDLIKYFTFSMIIFILGIWGILLNRRNILIMLMSIELMLLAVNLNFLVFSVSLDDMMGQVFALLVLTVAAAESAIGLAIFVITFRVRGTIAVEFINSIQG)

cat Araport11_pep_20220914 | sed "s/$in/$out/" > Araport11_pep_20220914_fixed
```
```
bash fixfile.sh
```

10e. Finally, I reran diamond on the new, fixed file.
```
nano run_diamond.sh
```
```
# Load diamond
spack load diamond@2.0.15%gcc@8.4.1

# Make database
diamond makedb --in zebrafish.1.protein.faa --db zebrafish.1.protein.db

# Run diamond
diamond \
        blastp \
        --db zebrafish.1.protein.db.dmnd \
        --query Araport11_pep_20220914_fixed \
        --out arabidopsis_2_zebrafish.txt \
        --threads 50
```
```
bash run_diamond.sh
```