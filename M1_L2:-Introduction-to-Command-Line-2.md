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

10a. Run the same commands using the program "Diamond".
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

* Top 10 hits from diamond.
```
head -n 10 arabidopsis_2_zebrafish.txt
```
```
AT1G01040.1     XP_005158723.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     XP_005158722.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     XP_021322789.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     XP_021322790.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     XP_021322791.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     NP_001154925.1  24.9    1524    806     49      250     1646    35      1347    4.13e-74        276
AT1G01040.1     NP_001295492.1  24.5    571     323     17      250     779     298     801     6.73e-20        98.6
AT1G01040.1     NP_001293024.1  22.8    552     343     20      250     774     252     747     2.88e-18        93.2
AT1G01040.1     XP_009297544.1  25.0    563     316     20      245     778     1       486     4.46e-15        82.4
AT1G01040.1     NP_001244086.1  25.0    563     316     20      245     778     1       486     4.46e-15        82.4
```