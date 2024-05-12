# Final Project: _Franklinia alatamaha_ ORG.One Assemblies
## Zane Smith & Shade Niece
## Important Links:
* Project Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia`
* Link to [project manuscript](https://docs.google.com/document/d/1NmDOv0MZUVtPatbTOfaxIFEl_YXEmSH8XHpirv1W3TA/edit).

***

<details><summary> 00. Downloading <i>Camellia sinensis</i> references </summary>
<p>

Before beginning, we downloaded the following genome references from NCBI and stored them in the following directories to use later in the analysis.
| Genome | NCBI Accession | Directory |
| ------------- | ------------- | ------------- |
| Camellia sinensis chromosome-scale genome  | GCA_963931765.1  | `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/Csinensis_genome` |
| Camellia sinensis mitochondria | NC_043914.1  | `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/organelle_genomes` |
| Camellia sinensis chloroplast | MH460639.1  | `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/organelle_genomes`  |

</details>
</p>

***

<details><summary> 01. LongQC </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/01_longqc`

## LongQC

1. We linked the raw sequence reads to the longqc directory
```
ln -s ../../raw_data/concatenated_reads/*/franklinia_*.fastq.gz .
```

2. Run longqc.
```
nano run_longqc.sh
```
```
#spack install squashfuse
spack load apptainer
spack load squashfuse

# raw data path
filepath_1=/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/raw_data/concatenated_reads/C1-4
file_1=franklinia_C1-4.fastq.gz
file_1_out=$(echo "$file_1" | sed 's/.fastq.gz/.longQC/')

filepath_2=/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/raw_data/concatenated_reads/I33
file_2=franklinia_I33.fastq.gz
file_2_out=$(echo "$file_2" | sed 's/.fastq.gz/.longQC/')

filepath_3=/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/raw_data/concatenated_reads/I58-88
file_3=franklinia_I58-88.fastq.gz
file_3_out=$(echo "$file_3" | sed 's/.fastq.gz/.longQC/')

filepath_4=/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/raw_data/concatenated_reads/I84
file_4=franklinia_I84.fastq.gz
file_4_out=$(echo "$file_4" | sed 's/.fastq.gz/.longQC/')

echo $filepath_1

apptainer exec -B $PWD,$filepath_1 longqc_latest.sif \
        longQC.py sampleqc \
                -x ont-ligation \
                -p 10 \
                -o $file_1_out/ \
                $filepath_1/$file_1
echo $filepath_2
apptainer exec -B $PWD,$filepath_2 longqc_latest.sif \
        longQC.py sampleqc \
                -x ont-ligation \
                -p 10 \
                -o $file_2_out/ \
                $filepath_2/$file_2

echo $filepath_3
apptainer exec -B $PWD,$filepath_3 longqc_latest.sif \
        longQC.py sampleqc \
                -x ont-ligation \
                -p 10 \
                -o $file_3_out/ \
                $filepath_3/$file_3

echo $filepath_4
apptainer exec -B $PWD,$filepath_4 longqc_latest.sif \
        longQC.py sampleqc \
                -x ont-ligation \
                -p 10 \
                -o $file_4_out \
                $filepath_4/$file_4
```
```
bash run_longqc.sh
```

3. Genome statistics are included in the project manuscript.

</details>
</p>

***

<details><summary> 02. Flye: Assembly </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/02_flye`

## Flye

1. First, we created a conda environment to install flye.
```
mamba create -n flye -c bioconda flye
```

2. Next, we linked the raw reads into this directory.
```
ln -s ../../raw_data/concatenated_reads/*/*fastq.gz .
```

3. We then ran flye on all four Franklinia accessions.
```
nano run_flye.sh
```
```
for file in *fastq.gz
do
        outfile=$(echo "$file" | sed 's/.fastq.gz//')
        flye --nano-hq $file \
                --genome-size 790m \
                --out-dir $outfile\_outputs \
                --scaffold \
                --threads 10
done
```
```
bash run_flye.sh
```

4. Then, we renamed the assemblies in each output directory.
```
mv franklinia_C1-4_outputs/assembly.fasta franklinia_C1-4_outputs/franklinia_C1-4.fasta
mv franklinia_I33_outputs/assembly.fasta franklinia_I33_outputs/franklinia_I33.fasta
mv franklinia_I58-88_outputs/assembly.fasta franklinia_I58-88_outputs/franklinia_I58-88.fasta
mv franklinia_I84_outputs/assembly.fasta franklinia_I84_outputs/franklinia_I84.fasta
```

5. We used BBMAP to generate initial stats.
```
nano run_bbmap_stats.sh
```
```
eval "$(conda shell.bash hook)"
conda activate bbmap

for dir in frank*
do
        for file in $dir/*.fasta
        do
                outfile=$(basename $file | sed 's/.fasta/.stats.txt/')
                /home/zsmith10/miniconda3/envs/bbmap/bin/stats.sh -Xmx20g \
                        in=$file \
                        > $dir/$outfile
        done
done
```
```
bash run_bbmap_stats.sh
```

</details>
</p>

***

<details><summary> 03. Compleasm: Reimplementation of BUSCO </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/03_compleasm`

## Compleasm
1. To assess completeness, we ran compleasm to generate higher accuracy BUSCO statistics directly on the assemblies in `02_flye`, outputting the results into this directory.
```
nano run_compleasm.sh
```
```
eval "$(conda shell.bash hook)"
conda activate compleasm

for dir in /pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/02_flye/*_outputs
do
        for assembly in $dir/*assembly.fasta
        do
                outfile=$(basename "$dir")
                echo "$outfile"

                compleasm \
                        run \
                        -a $assembly \
                        -o ./$outfile \
                        -t 10 \
                        -l embryophyta
        done
done
```
```
bash run_compleasm.sh
```

2. The completeness results are reported in the project manuscript.

</details>
</p>

***

<details><summary> 04. FCS-GX: NCBI Contaminant Screen </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/04_fcs-gx`

## FCS-GX

1. To avoid issues with the containers, we copied our assemblies into this directory.
```
cp ../02_flye/*/*fasta .
```

2. Then, we ran FCS-GX to identify and remove contaminant sequences.
```
nano run_fcs-gx.sh
```
```
eval "$(conda shell.bash hook)"
conda activate singularity

# I've included the following just to make sure all of the pathing is correct for the sif file/database.
export FCS_DEFAULT_IMAGE=/pickett_sphinx/software/FCS/fcs-gx.sif
SOURCE_DB_MANIFEST="https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/database/latest/all.manifest"
LOCAL_DB="/pickett_sphinx/software/FCS/databases"

# Path to database
GXDB_LOC="/pickett_sphinx/software/FCS/databases"

# NCBI Tax ID
taxonomy_id=182302

for file in *fasta
do
        python3 /pickett_sphinx/software/FCS/fcs.py screen genome \
                --fasta $file \
                --out-dir gx_out \
                --gx-db "$GXDB_LOC/gxdb" \
                --tax-id $taxonomy_id \
                --contam-fasta-out \
                >& ./$outdir\_screen_fcs.log
done

for file in *fasta
do
        prefix=$(echo "$file" | sed 's/.fasta//')
        contam_out=$(echo "$file" | sed 's/.fasta/.contam.fasta/')
        cleaned_out=$(echo "$file" | sed 's/.fasta/.decontam.fasta/')
        action_report=$(ls -1 $prefix.$taxonomy_id.fcs_gx_report.txt)

        echo "$file"
        echo "$action_report"
        echo "$cleaned_out"

        python3 /pickett_sphinx/software/FCS/fcs.py \
                clean genome \
                --input=$file \
                --action-report=$action_report \
                --contam-fasta-out=$contam_out \
                --output=$cleaned_out
done
```
```
bash run_fcs-gx.sh
```

3. The following is an example of contaminants from the I33 assembly.
```
##[["FCS genome report", 2, 1], {"git-rev": "v0.5.0+branch--HEAD", "run-date": "Thu May  9 04:33:39 2024", "db": {"build-date": "2023-01-24", "seqs": 3025824, "Gbp": 709.264}, "run-in$
#seq_id start_pos       end_pos seq_len action  div     agg_cont_cov    top_tax_name
contig_6961     1       5642517 5642517 EXCLUDE prok:high GC Gram+      97      Mycobacterium numidiamassiliense
contig_7744     1       246533  246533  EXCLUDE prok:high GC Gram+      66      Mycobacterium parascrofulaceum
```

</details>
</p>

***

<details><summary> 05. FCS-adaptor </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/05_fcs-adaptor`

## FCS-adaptor

1. Thereafter, we copied the decontaminated sequences into the FCS-adaptor directory.
```
cp ../04_fcs-gx/*decontam.fasta .
```

2. Next, we ran FCS-adaptor to remove ONT adaptors.
```
nano run_fcs-adaptor.sh
```
```
# Download the FCS-adaptor script
curl -LO https://github.com/ncbi/fcs/raw/main/dist/run_fcsadaptor.sh

# adjust permissions for the run script
chmod 755 run_fcsadaptor.sh

# Make in and out directories
mkdir hap1_adaptor_out hap2_adaptor_out

# Activate conda environment for singularity
eval "$(conda shell.bash hook)"
conda activate singularity

# Put files in inputdir

# Download the FCS-adaptor image
curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-adaptor.sif -Lo fcs-adaptor.sif

# Run FCS-adaptor
for file in *fasta
do
        outdir=$(echo "$file" | sed 's/.fasta/trimmed.out')
        ./run_fcsadaptor.sh \
                --fasta-input $file \
                --output-dir ./$outdir \
                --euk \
                --container-engine singularity \
                --image fcs-adaptor.sif
done
```
```
bash run_fcs-adaptor.sh
```

</details>
</p>

***

<details><summary> 06. Organelle Removal </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/06_remove-organelles`

## Organelle Removal

1. To simplify organelle removal, we concatenated the chloroplast and mitochondrial references together in the `franklinia/organelle_genomes` directory
```
# combine organelle genomes for mapping
cat *fasta > Csinensis_organelles.fasta
```

2. We then copied over the decontaminated and adaptor-trimmed sequences and linked the concatenated organelle genome file.
```
cp -r ../05_fcs-adaptor/cleaned_sequences/ .
ln -s /pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/organelle_genomes/Csinensis_organelles.fasta .
```

3. Next we ran a series of custom python scripts to remove the mitrochondrial and chloroplast sequences from the assemblies.
* Step 1: Align draft genomes to organelle assemblies.
```
nano run_step1_minimap2_align2organelles.sh
```
```
eval "$(conda shell.bash hook)"
conda activate minimap2

organelle_reference=$(ls -1 *organelles.fasta)

# Align to both organelles
for fasta in cleaned_sequences/*fasta
do
        echo $fasta
        paf_out=$(echo "$fasta" | sed 's/.fasta/.paf/')

        minimap2 \
                -t 10 \
                -x asm5 \
                $fasta \
                $organelle_reference \
                > $paf_out
done
```
```
bash run_step1_minimap2_align2organelles.sh
```

* Step 2: Find scaffolds with high coverage.
```
nano run_step2_find_scaffolds_by_paf_coverage.sh
```
```
for paf in cleaned_sequences/*paf
do
        paf_out=$(basename $paf | sed 's/.paf/.organelle_list.txt/')

        python3 find_scaffolds_by_paf_coverage.py \
                $paf \
                > $paf_out
done
```
```
bash run_step2_find_scaffolds_by_paf_coverage.sh
```

* Step 3: Remove organelle contigs.
```
nano run_step3_remove_organelle_contigs.sh
```
```
for fasta in cleaned_sequences/*decontam.fasta
do
        list=$(basename $fasta | sed 's/.fasta/.organelle_list.txt/')
        python remove_contigs_by_name.py \
                $list \
                $fasta
done
```
```
bash run_step3_remove_organelle_contigs.sh
```

</details>
</p>

***

<details><summary> 07. RagTag: Scaffolding to _Camellia sinensis_ </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/07_ragtag`

## RagTag

1. First, we copied over our assembly drafts without organelle sequences and the Camellia sinensis genome.
```
cp ../06_remove-organelles/cleaned_sequences/*decontam_organelle-filtered.fasta .
cp /pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/Csinensis_genome/Csinensis_genome.fasta .
```

2. Next, we removed the unplaced scaffolds from the Camellia sinensis reference to simplify downstream visualization in SyRI. Of note, in a real-world scenario, we would *not* remove these scaffolds.
```
nano strip_scaffolds.sh
```
```
# Check Chr number
#echo "Hap1 Chromosome Count: "
#grep '>' $hap1_fasta_ragtag | wc -l

#echo "Hap2 Chromosome Count: "
#grep '>' $hap2_fasta_ragtag | wc -l

for hap_fasta in Csin*fasta
do
        hap_ChrOnly=$(echo $hap_fasta | sed 's/.fasta/.ChrOnly.fasta/')
        awk '/^>/{if(++count<=15)print $0; else exit} !/^>/' $hap_fasta > $hap_ChrOnly
        echo "$hap_ChrOnly"
        echo "Haplotype Chromosome Count: "
        grep '>' $hap_ChrOnly | wc -l
done
```
```
bash strip_scaffolds.sh
```

3. We then used RagTag to align the draft Franklinia genomes to the Camellia sinensis reference.
```
nano run_ragtag.sh
```
```
eval "$(conda shell.bash hook)"
conda activate ragtag

for file in franklinia*fasta
do
        outdir=$(echo "$file" | sed 's/.fasta/.RAGTAG.out/')
        echo $file
        echo $outdir

        ragtag.py scaffold \
                /pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/07_ragtag/Csinensis_genome.ChrOnly.fasta \
                $file \
                -t 10 \
                -C \
        && \
        mv ragtag_output $outdir
done

# Rename files in each ragtag directory with the file prefix
for dir in *.RAGTAG.out
do
        echo "$dir"
        for file in "$dir"/*
        do
                echo "$file"
                renamed_files=$(echo "$file" | sed -e "s@ragtag.scaffold@${dir}@")
                echo "$renamed_files"
                mv $file $renamed_files
        done
done
```
```
bash run_ragtag.sh
```

</details>
</p>

***

<details><summary> 08. SyRI & plotsr Synteny Analysis </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/08_syri`

## SyRI

1. To start off, we copied our chromosome-only Camellia sinensis reference, as well as our scaffolded Franklinia assemblies.
```
cp ../07_ragtag/*RAGTAG.out/*fasta .
cp ../07_ragtag/*ChrOnly* .
```

2. We then removed the Chromosome 0 scaffold from each Franklinia assembly, which was composed of all sequences that did not align the Camellia sinensis genome, and we renamed the chromosomes according to the Camellia sinensis reference by removing the `_RagTag` suffix appended to the Franklinia chromosome names.
```
nano run_strip_scaffolds.sh
```
```
for hap_fasta in frank*fasta
do
        hap_ChrOnly=$(echo $hap_fasta | sed 's/.fasta/.ChrOnly.fasta/')
        awk '/^>/{if(++count<=15)print $0; else exit} !/^>/' $hap_fasta > $hap_ChrOnly
        echo "$hap_ChrOnly"
        echo "Haplotype Chromosome Count: "
        grep '>' $hap_ChrOnly | wc -l
done

for fasta in frank*ChrOnly.fasta
do
        out_fasta=$(echo "$fasta" | sed 's/.fasta/.Matched.fasta/')
        cat $fasta | sed 's/_RagTag//g' > $out_fasta
done

```
```
bash run_strip_scaffolds.sh
```

3. Before running SyRI and plotsr, we created a genome names file to label the final figure.
```
nano genome_names.txt
```
```
#file   name
Csinensis_genome.ChrOnly.fasta  Camellia sinensis
franklinia_C1-4.decontam_organelle-filtered.RAGTAG.out.ChrOnly.Matched.fasta    Franklinia: C1-4
franklinia_I33.decontam_organelle-filtered.RAGTAG.out.ChrOnly.Matched.fasta     Franklinia: I33
franklinia_I58-88.decontam_organelle-filtered.RAGTAG.out.ChrOnly.Matched.fasta  Franklinia: I58-88
franklinia_I84.decontam_organelle-filtered.RAGTAG.out.ChrOnly.Matched.fasta     Franklinia: I84
```

4. We then ran SyRI and plotsr in a combined script to produce a synteny plot of Camellia sinensis versus the four Franklinia genomes.
```
nano run_plotsr.sh
```
```
eval "$(conda shell.bash hook)"
conda activate syri

## Fastas
franklinia_1=$(ls -1 *C1*ChrOnly.Matched.fasta)
franklinia_2=$(ls -1 *I33*ChrOnly.Matched.fasta)
franklinia_3=$(ls -1 *I58*ChrOnly.Matched.fasta)
franklinia_4=$(ls -1 *I84*ChrOnly.Matched.fasta)
tea=$(ls -1 *Csinensis*ChrOnly.fasta)

BAM=franklinia-to-tea.bam
base=$(echo $BAM | sed 's/.bam//')

# Load minimap2
spack load /b7zjybq

# Align genomes
minimap2 -ax asm5 -t 10 --eqx $tea $franklinia_1 \
 | samtools sort -O BAM - > A_B.bam
samtools index A_B.bam

minimap2 -ax asm5 -t 10 --eqx $franklinia_1 $franklinia_2 \
 | samtools sort -O BAM - > B_C.bam
samtools index B_C.bam

minimap2 -ax asm5 -t 10 --eqx $franklinia_2 $franklinia_3 \
 | samtools sort -O BAM - > C_D.bam
samtools index C_D.bam

minimap2 -ax asm5 -t 10 --eqx $franklinia_3 $franklinia_4 \
 | samtools sort -O BAM - > D_E.bam
samtools index C_D.bam

eval "$(conda shell.bash hook)"
conda activate singularity

# Run syri to establish synteny
# Running syri for finding structural rearrangements between A and B
singularity exec -B $PWD /home/zsmith10/software/syri_1.5.3--py38h3a7dea9_0.sif \
        syri -c A_B.bam -r $tea -q $franklinia_1 -F B --prefix A_B_
# Running syri for finding structural rearrangements between B and C
singularity exec -B $PWD /home/zsmith10/software/syri_1.5.3--py38h3a7dea9_0.sif \
        syri -c B_C.bam -r $franklinia_1 -q $franklinia_2 -F B --prefix B_C_
# Running syri for finding structural rearrangements between C and D
singularity exec -B $PWD /home/zsmith10/software/syri_1.5.3--py38h3a7dea9_0.sif \
        syri -c C_D.bam -r $franklinia_2 -q $franklinia_3 -F B --prefix C_D_
# Running syri for finding structural rearrangements between C and D
singularity exec -B $PWD /home/zsmith10/software/syri_1.5.3--py38h3a7dea9_0.sif \
        syri -c D_E.bam -r $franklinia_3 -q $franklinia_4 -F B --prefix D_E_

# Visualize syri results with plotsr
singularity exec -B $PWD /home/zsmith10/software/plotsr_1.1.0--pyh7cba7a3_0.sif \
plotsr \
    --sr A_B_syri.out \
    --sr B_C_syri.out \
    --sr C_D_syri.out \
    --sr D_E_syri.out \
    --genomes genome_names.txt \
    -o Csinensis-to-Falatamaha_plot.png
```
```
bash run_plotsr.sh
```

5. See full plot below or in the project manuscript.
<details><summary> Synteny Plot </summary>
<p>
![Csinensis-to-Falatamaha_plot](https://github.com/zanecolesmith/Smith_EPP531_AppliedGenomeAnalytics/assets/115577973/176f8465-8305-425e-bb4c-4ba5b4a837c6)


</details>
</p>

</details>
</p>

***

<details><summary> 09. Final Genome Statistics </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/09_final_stats`

## Final Genome Statistics

1. We first copied our RagTag-scaffolded assemblies to generate a second round of statistcs.
```
cp ../07_ragtag/*RAGTAG.out/*fasta .
```

2. Next, we reran BBMAP stats.
```
nano run_bbmap_stats.sh
```
```
eval "$(conda shell.bash hook)"
conda activate bbmap

for file in *.fasta
do
        outfile=$(basename $file | sed 's/.fasta/.stats.txt/')
        /home/zsmith10/miniconda3/envs/bbmap/bin/stats.sh -Xmx20g \
                in=$file \
                > $outfile
done
```
```
bash run_bbmap_stats.sh
```

3. Finally, we re-ran compleasm
```
nano run_compleasm.sh
```
```
eval "$(conda shell.bash hook)"
conda activate compleasm

for assembly in *.fasta
do
        outfile=$(basename "$assembly" | sed 's/.fasta/.BUSCO.out/')
        echo "$outfile"

        compleasm \
                run \
                -a $assembly \
                -o ./$outfile \
                -t 10 \
                -l embryophyta
done
```
```
bash run_compleasm
```

4. Once again, all statistics are available in the project manuscript linked at the top of this wiki.

</details>
</p>

***