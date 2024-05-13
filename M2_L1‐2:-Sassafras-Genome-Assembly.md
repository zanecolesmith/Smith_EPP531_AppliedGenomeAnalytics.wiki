## Sassafras Genome Assembly

<details><summary> 01. LongQC </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/analysis/01_longqc`

1. Link HiFi reads.
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/m84109_240206_204137_s2.hifi_reads.bc2017.bam.pbi .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/gbru.m84109_240206_204137_s2.hifi_reads.bc2017.bam.md5 .
```

2. Link HiC reads.
```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```

3. Add longqc sif to bashrc.
```
export PATH=$PATH:/pickett_shared/software/apptainer_unprivileged/bin/
source ~/.bashrc
apptainer exec -B $PWD /sphinx_local/images/longqc_latest.sif* longQC.py --version
```

4. Run longqc.
```
#spack install squashfuse
spack load apptainer
spack load squashfuse

# raw data path
filepath=/pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi

apptainer exec -B $PWD,$filepath /sphinx_local/images/longqc_latest.sif \
        longQC.py sampleqc \
                -x pb-hifi \
                -p 4 \
                -o longqc_out/ \
                $filepath/m84109_240206_204137_s2.hifi_reads.bc2017.bam
```

</p>
</details>

***

<details><summary> 02. Seqtk: Downsampling </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/02_seqtk`

* Note: We ultimately didn't run downsampled reads for our assigned test assemblies.

1. To prepare the reads on ISAAC, I changed into my raw data directory and ran the following:
```
cd /lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/raw_data/PacBioHiFi
```
```
nano run_bam2fastq.qsh
```
```
bedtools bamtofastq -i m84109_240206_204137_s2.hifi_reads.bc2017.bam -fq sassafras_bedtools_HiFi_reads.fq
```
```
bash run_bam2fastq.qsh
```

2. Next, I linked these reads into my seqtk working directory.
```
ln -s ../../raw_data/PacBioHiFi/sassafras_HiFi_reads.fq .
```

3. I ran seqtk to downsample my reads to 30X as per the in-class exercise.
```
nano run_seqtk_downsample.qsh
```
```
#!/bin/bash
#SBATCH --job-name=seqtk
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=150G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus-bigmem
#SBATCH --qos=campus-bigmem
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate seqtk

seqtk sample \
        -s100 \
        sassafras_HiFi_reads.fq \
        1587470.68 \
        > sassafras_HiFi_reads_ds-30X.fq
```
```
sbatch run_seqtk_downsample.qsh
```
</p>
</details>

***

<details><summary> 03. Hifiasm: Diploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_diploid`

1. Link raw data.
```
../../raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R*.fastq.gz
../../raw_data/PacBioHiFi/sassafras_HiFI_reads.fq
```

2. Run hifiasm on the following parameters to test two diploid assemblies.
* Test 1: `-u 1` and `-s 0.40`
* Test 2: `-u 1` and `-s 0.45`

```
nano run_hifiasm.qsh
```
```
#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=30
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=72:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.0

echo "HiFi Reads: $hifi_reads"
echo "ONT Reads: $ont_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s40_1700m_u \
        -t 30 \
        --hg-size 1700m \
        -s 0.40 \
        -u 1 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s40_1700m_u.log

hifiasm \
        -o ${outfile}_s45_1700m_u \
        -t 30 \
        --hg-size 1700m \
        -s 0.45 \
        -u 1 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s45_1700m_u.log
```
```
sbatch run_hifiasm.qsh
```

4. We then converted the GFA files to FASTA format with gfatools.
```
nano run_gfa2fasta.qsh
```
```
for file in *.gfa
do
    outfile=$(basename $file | sed 's/.gfa/.fasta')
    gfatools \
        gfa2fa \
        $file \
        $outfile
done
```
```
sbatch run_gfa2fasta.qsh
```

5. Finally, we used BBmap to generate some basic stats.
```
nano run_bbmap.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate bbmap

# get stats

# hap1
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.hap1.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.hap1.p_ctg.stats.txt

# hap2
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.hap2.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.hap2.p_ctg.stats.txt

# primary
/nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
in=sassafrass_v1.0_s55.hic.p_ctg.fasta \
> sassafrass_v1.0_s55.hic.p_ctg.stats.txt
```
```
sbatch run_bbmap.qsh
```


</p>
</details>

***

<details><summary> 03. Hifiasm: Tetraploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_polyploid`

1. Link raw data.
```
../../raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R*.fastq.gz
../../raw_data/PacBioHiFi/sassafras_HiFI_reads.fq
```

2. Retry assemblies using tetraploid parameters. Here, I ran an initial test with default settings, then followed up with adjusted parameters based on the initial tetraploid assembly test. For the test run...

```
nano run_hifiasm.qsh
```
```
#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=168:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.1_4n

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s55_4n \
        -t 30 \
        --hg-size 900m \
       --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s55_4n.log
```
```
sbatch run_hifiasm.qsh
```

3. I then used the unitig assembly to refine the genome size and adjusted down the -s parameter due to uneven haplotype size estimates (from 800-900 Mb). The estimated haploid genome size based on the unitig assembly is: ~3.547 Gb / 4 haplotypes = ~887Mb
```
nano run_hifiasm.qsh
```
```
#!/bin/bash
#SBATCH --job-name=hifiasm
#SBATCH --nodes=1
#SBATCH --ntasks=40
#SBATCH --mem=400G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=168:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu
#SBATCH -o %x_%A_%a.out
#SBATCH -e %x_%A_%a.err

eval "$(conda shell.bash hook)"
conda activate hifiasm

hifi_reads=sassafras_HiFi_reads.fq
hic_r1=salbidum01_1334141_S3HiC_R1.fastq.gz
hic_r2=salbidum01_1334141_S3HiC_R2.fastq.gz
outfile=sassafrass_v1.1_4n

echo "HiFi Reads: $hifi_reads"
echo "HiC Read 1: $hic_r1"
echo "HiC Read 2: $hic_r2"

hifiasm \
        -o ${outfile}_s40_4n \
        -t 40 \
        -s 0.40 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s40_4n.log

hifiasm \
        -o ${outfile}_s45_4n \
        -t 40 \
        -s 0.45 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s45_4n.log

hifiasm \
        -o ${outfile}_s50_4n \
        -t 40 \
        -s 0.50 \
        --hg-size 887m \
        --n-hap 4 \
        --h1 $hic_r1 \
        --h2 $hic_r2 \
        $hifi_reads \
        >& hifiasm_sassafrass_s50_4n.log

```
```
sbatch run_hifiasm.qsh
```

4. We then converted the GFA files to FASTA format with gfatools. The normal awk way that we convert these GFAs to FASTA does not work properly.
```
nano run_gfa2fasta.qsh
```
```
for file in *.gfa
do
    outfile=$(basename $file | sed 's/.gfa/.fasta')
    gfatools \
        gfa2fa \
        $file \
        $outfile
done
```
```
sbatch run_gfa2fasta.qsh
```
5. Finally, we used BBmap to generate some basic stats.
```
nano run_bbmap.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_bbmap_stats
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate bbmap

# get stats

for file in *hic*.fasta
do
    outfile=$(basename $file | sed 's/.fasta/.stats.txt/')

    /nfs/home/lwy647/.conda/envs/bbmap/bin/stats.sh -Xmx20g \
    in=$file \
    > $outfile
done

```
```
sbatch run_bbmap.qsh
```


</p>
</details>

***

<details><summary> 04. BUSCO: Diploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/04_busco_diploid`

1. First, I linked my diploid contig-level assembly over.
```
ln -s /lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_diploid/sassafrass_v1.0_s55_4n.hic.p_ctg.fasta .
```

2. Then, I ran BUSCO to assess the relative completeness of the genome.
```
#!/bin/bash
#SBATCH --job-name=run_busco
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=40G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate busco

busco \
        -i sassafrass_v1.0_s55.hic.p_ctg.fasta \
        -m genome \
        -l embryophyta_odb10 \
        -c 20 \
```

</p>
</details>

***

<details><summary> 04. BUSCO: Tetraploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/04_busco_polyploid`

1. First, I linked my tetraploid contig-level assembly over.
```
ln -s /lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/03_hifiasm_diploid/sassafrass_v1.0_s55_4n.hic.p_ctg.fasta .
```

2. Then, I ran BUSCO to assess the relative completeness of the genome.
```
#!/bin/bash
#SBATCH --job-name=run_busco
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=40G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"

conda activate busco

busco \
        -i sassafrass_v1.0_s55_4n.hic.p_ctg.fasta \
        -m genome \
        -l embryophyta_odb10 \
        -c 20 \
```

</p>
</details>

***

<details><summary> 05. Remove Chloroplast </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/05_remove_chloroplast`

1. First, we copied over our reads.
```
cp ../04_busco_polyploid/sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta
```

2. Then, we mapped the assembly to chloroplast.
```
nano run_minimap2chloro.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_minimap2chloroplast
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2

chloroplast_genome=(s.albidum_chloroplast.fasta)
primary_in=(sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta)
primary_cp_out=$(basename $primary_in | sed 's/.fasta/.cp_alignments.paf/')

# Chloroplast alignments
minimap2 \
        -t 10 \
        -x asm5 \
        $primary_in \
        $chloroplast_genome \
        > $primary_cp_out
```
```
bash run_minimap2chloro.qsh
```

3. Next we found the organelle scaffold by coverage.
```
nano run_find_scaffolds_by_paf_coverage.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_minimap2chloroplast
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate python

python3 find_scaffolds_by_paf_coverage.py sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.cp_alignments.paf > sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.cp_list.txt

```
```
bash run_find_scaffolds_by_paf_coverage.qsh
```

4. Finally, we removed the organelle sequences.
```
nano run_remove_contigs_by_name.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_remove_contigs_by_name
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate biopython

python3 remove_contigs_by_name.py sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.cp_list.txt sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta

```
```
bash run_remove_contigs_by_name.qsh
```

</p>
</details>

***

<details><summary> 06. Remove Mitochondria </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/06_remove_mitochondria`

1. First, we copied over our reads with chloroplasts removed.
```
cp ../04_busco_polyploid/sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta.filtered .
```

2. Then, we mapped this assembly to the mitochondrial reference for Cinnamomum camphora.
```
nano run_minimap2mito.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_minimap2mito
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2

mt_genome=(c.camphora_mitochondria.fasta)
primary_in=(sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta.filtered)
primary_cp_out=$(basename $primary_in | sed 's/.fasta.filtered/.mt_alignments.paf/')

# Chloroplast alignments
minimap2 \
        -t 10 \
        -x asm5 \
        $primary_in \
        $mt_genome \
        > $primary_cp_out

```
```
bash run_minimap2mito.qsh
```

3. Next we found the organelle scaffold by coverage.
```
nano run_find_scaffolds_by_paf_coverage.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_minimap2mitochondria
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate python

python3 find_scaffolds_by_paf_coverage.py sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.mt_alignments.paf > sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.mt_list.txt
```
```
bash run_find_scaffolds_by_paf_coverage.qsh
```

4. Finally, we removed the organelle sequences.
```
nano run_remove_contigs_by_name.qsh
```
```
#!/bin/bash
#SBATCH --job-name=run_remove_contigs_by_name
#SBATCH --nodes=1
#SBATCH --ntasks=10
#SBATCH --mem=10G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=1:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate python

```
```
bash run_remove_contigs_by_name.qsh
```

</p>
</details>

***

<details><summary> 07. BUSCO - After Organelle Removal </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/07_busco_post-organelle-removal`

1. After removing the organelles, we copied over the draft assembly and re-ran BUSCO to evaluate completeness.
```
cp ../sassafrass_v1.2_combined-runs_4n_s55.hic.hap4.p_ctg.fasta.filtered.filtered .
```
```
nano run_busco.sh
```
```
#!/bin/bash
#SBATCH --job-name=run_busco
#SBATCH --nodes=1
#SBATCH --ntasks=20
#SBATCH --mem=50G
#SBATCH -A ACF-UTK0032
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=3:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=lwy647@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate busco

fasta=$(ls -1 *fasta.filtered.filtered)
BUSCO_out=$(basename $fasta | sed 's/.fasta.filtered.filtered/.BUSCO/')

busco \
        -i $fasta \
        -m genome \
        -l embryophyta_odb10 \
        -c 20 \
        --out $BUSCO_out
```
```
bash run_busco.sh
```
* Results:
```
        ***** Results: *****

        C:97.4%[S:89.7%,D:7.7%],F:0.8%,M:1.8%,n:1614
        1573    Complete BUSCOs (C)
        1448    Complete and single-copy BUSCOs (S)
        125     Complete and duplicated BUSCOs (D)
        13      Fragmented BUSCOs (F)
        28      Missing BUSCOs (M)
        1614    Total BUSCO groups searched

Assembly Statistics:
        905     Number of scaffolds
        905     Number of contigs
        904202501       Total length
        0.000%  Percent gaps
        12 MB   Scaffold N50
        12 MB   Contigs N50


Dependencies and versions:
        hmmsearch: 3.1
        bbtools: 39.01
        metaeuk: 6.a5d39d9
        busco: 5.6.1

```

</p>
</details>

***

<details><summary> 08. Juicer </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/08_juicer`

## DEPRECATED in favor of YaHS

1. After linking over our assembly, we ran juicer using a wrapper.
```
nano run_juicer.sh
```
```


# This script assumes your assemblies are in fasta format and have the ".fasta" extension. If you are using the ".fa" extension, either rename your files
# or replace your file extensions in the scripts below.

##################
##### Set-Up #####
##################

##########################################################################################################################################
# Enter your paths **not including file names** in the empty parantheses below. Also, **do not** include a trailing slash.
# Example:
#path2fastas=(/pickett_flora/projects/ash_longread_genomes/hifi_assemblies/hifi_novogene_12.2023/analysis/11_FCS/cleaned_fastas//pickett_flora/projects/ash_longread_genomes/hifi_assem$

# Enter path to fasta assemblies here.
path2fastas=(./raw_assembly)

# Enter path to raw hic reads here.
path2hic_reads=(/pickett_sphinx/projects/EPP531_AGA/zsmith10/raw_data/Hi-C/results/salbidum01_1334140/Hi-C)

###########################################################################################################################################

# Establish filepathing (no action required)
hap1=($path2fastas/*hap4*.fasta)
#hap2=($path2fastas/*hap2*cp_filtered*mt_filtered*.fasta)
hic_R1=($path2hic_reads/*R1.fastq.gz)
hic_R2=($path2hic_reads/*R2.fastq.gz)

# Establish arguments for juicer proper
project_dir=($(pwd))
hap1_juicer=($(basename $hap1))
#hap2_juicer=($(basename $hap2))
base_hap1_juicer=($(basename $hap1 | sed 's/.fasta//'))
#base_hap2_juicer=($(basename $hap2 | sed 's/.fasta//'))

## Add juicer to path
export PATH=$PATH:/pickett_shared/software/juicer-1.6/CPU/juicer.sh

# Load dependencies: BWA & Java
spack load bwa
spack load /wgx2dcw

# Create directory structure
mkdir references
mkdir restriction_sites
mkdir fastq

# Link Juicer scripts and executable
ln -s /pickett_shared/software/juicer-1.6/AWS/common scripts
## The following have already been performed on Flora.
# wget https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools_1.22.01.jar
# mv juicer_tools_1.22.01.jar scripts/common/
# ln -s juicer_tools_1.22.01.jar juicer_tools.jar

# Link files to their respective directories.
## Assmeblies go in restriction_sites directory
ln -s $hap1 references
#ln -s $hap2 references

## HiC reads go in the fastq directory.
ln -s $hic_R1 fastq
#ln -s $hic_R2 fastq

# Index assemblies
if [ -e "$project_dir/references/$hap2_juicer.amb" ]
then
        echo "Indexes found. Skipping to restriction site identification."
else
        for fasta in references/*fasta
        do
                bwa index $fasta
        done
fi

##################
#### Workflow ####
##################

# 01. Identify restriction sites
for fasta in references/*fasta
do
        base=$(basename $fasta | sed 's/.fasta//')
        echo "Executed command: python3 /pickett_flora/software/juicer-1.6/misc/generate_site_positions.py DpnII $base $fasta"
        python3 /pickett_shared/software/juicer-1.6/misc/generate_site_positions.py DpnII restriction_sites/$base $fasta
done

# 02 Estimate chromosome sizes
for file in restriction_sites/*DpnII.txt
do
        base=$(basename $file | sed 's/.txt//')
        awk 'BEGIN{OFS="\t"}{print $1, $NF}' $file > restriction_sites/$base.chrom.size
done

# 03. Juicer - Hap4
/pickett_shared/software/juicer-1.6/CPU/juicer.sh \
    -g $base_hap1_juicer \
    -t 4 \
    -S early \
    -d $project_dir \
    -D $project_dir \
    -z references/$hap1_juicer \
    -p restriction_sites/$base_hap1_juicer\_DpnII.chrom.size \
    -y restriction_sites/$base_hap1_juicer\_DpnII.txt \
    >& $base_hap1_juicer.juicer.out && \

# Run juicer clean-up scripts - only run if clean-up completes successfully.
./scripts/common/cleanup.sh && \

# Rename aligned directory in preparation for hap2 - only runs if juicer hap2 completes successfully.
mv aligned hap1_aligned
```
```
bash run_juicer.sh
```

</p>
</details>

***

<details><summary> 09. 3D-DNA </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/09_3ddna`

## DEPRECATED in favor of YaHS

</p>
</details>

***


<details><summary> 10. YaHS </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/10_yahs`

1. Instead of using juicer to map, we felt it was better to do it manually. The following is our workflow for mapping, indexing, adding read groups, and marking duplicates.
```
nano 
```
```
# Dependencies
# 1. openjdk - java
# 2. picard
# 3. bwa-mem2
# 4. samtools

# Load environment
eval "$(conda shell.bash hook)"
conda activate yahs

# Haps
path2hap1=./hap1
path2hap2=./hap2

# Draft genome & index
contigs_ref=($(ls -1 *fasta))
contigs_fai=($(echo "$path2hap1/${contigs_ref}.fai"))
contigs_bwa=($(echo "$path2hap1/${contigs_ref}.bwt.2bit.64"))

# Link hic files into hic_fastq directory
# Raw HiC reads
read_1=($(ls -1 hic_fastq/*_R1.fastq.gz))
read_2=($(echo "$read_1" | sed 's/_R1.fastq.gz/_R2.fastq.gz/'))

# Bam names
bam_out=($(echo "$contigs_ref" | sed 's/.fasta/.bam/'))
base=($(echo "$contigs_ref" | sed 's/.fasta//'))

# Index scaffolded reference
if [ -e $contigs_fai && $contigs_bwa ]
then
        echo "Found draft genome index. Skipping samtools indexing."
else
        samtools faidx $contigs_ref
        bwa-mem2 index $contigs_ref
fi

echo "The following files are being used for analysis."
echo "Draft Genome: $contigs_ref"
echo "Draft Genome Samtool Index: $contigs_fai"
echo "Draft Genome BWA Index: $contigs_bwa"
echo "HiC Read 1: $read_1"
echo "HiC Read 2: $read_2"

# Map HiC to Reference & output as BAM - parameters taken from juicer
# processes 320000000 in each batch for reproducibility regardless of thread count
# -S - skip mate rescue
# -P - skip pairing (mate rescue performed unless -S also in use)
# -5 - for split alignment, take the alignment with the smallest coordinate as primary
# -M - mark shorter split hits as secondary
bwa-mem2 mem \
        -K 320000000 \
        -SP5M \
        -t 20 \
        $contigs_ref \
        $read_1 \
        $read_2 \
        | samtools view -bSh > $bam_out

# Samtools
# Ref1: https://www.researchgate.net/post/Samtools_markdup_for_duplicate_removal_or_Picard
# Ref2: https://www.htslib.org/algorithms/duplicate.html
# Sort by name, rather than position
samtools sort \
        -@ 30 \
        -n \
        -o ${base}_namesorted.bam \
        $bam_out

# Add ms and MC tags for markdup to use later
samtools fixmate \
        -m \
        ${base}_namesorted.bam \
        ${base}_namesorted_fixmate.bam

# Markdup needs position order
samtools sort \
        -o ${base}_namesorted_fixmate_positionsort.bam \
        ${base}_namesorted_fixmate.bam

# Finally mark duplicates. Use -r flag to remove duplicates, and -s to print stats.
samtools markdup \
        -s \
        ${base}_namesorted_fixmate_positionsort.bam \
        ${base}_sorted_markdups.bam

# Add read groups
picard \
        AddOrReplaceReadGroups \
        I=${base}_sorted_markdups.bam \
        O=${base}_sorted_markdups.RG.bam \
        RGSM=${base}_sorted_markdups.bam \
        RGLB=${base}_sorted_markdups.bam \
        RGPL=illumina \
        RGPU=${base}_sorted_markdups.bam
```
```
bash 
```

2. Next, we ran YaHS to scaffold.
```
nano 02_run_yahs_scaffolding.sh
```
```
assembly=$(ls -1 *fasta)
markdup_bam=$(echo "$assembly" | sed 's/.fasta/_sorted_markdups.RG.bam/')

echo $assembly
echo $markdup_bam

/home/zsmith10/software/yahs/yahs \
        $assembly \
        $markdup_bam \
        -e GATC,CTNAG,TTAA,GANTC \
        -o Sassafras_v1.3_primary_perturb \
        -q 10 \
        --no-mem-check
```
```
bash 02_run_yahs_scaffolding.sh
```

3. We then generated stats with BBMAP.
```
nano 03_run_bbmap_stats.sh
```
```
eval "$(conda shell.bash hook)"
conda activate bbmap

for file in *_final.fa
do
        outfile=$(basename $file | sed 's/_final.fa/.stats.txt/')
        /home/zsmith10/miniconda3/envs/bbmap/bin/stats.sh \
                in=$file \
                > $outfile
done

```
```
bash 03_run_bbmap_stats.sh
```

4. Finally, we built Hi-C contact maps for manual curation in Juicebox.
```
nano 04_run_yahs_hic-maps.sh
```
```
# cd /home/zsmith10/software/juicer
# wget https://s3.amazonaws.com/hicfiles.tc4ga.com/public/juicer/juicer_tools.1.9.9_jcuda.0.8.jar

# Load Samtools
eval "$(conda shell.bash hook)"
conda activate yahs

# Scaffolded reference
contigs_ref=($(ls -1 *_final.fa))
bam=($(ls -1 *_sorted_markdups.RG.bam))
contigs_fai=($(ls -1 *.fai))

# Index scaffolded reference
#samtools faidx $contigs_ref

# HiC fastq files
read_1=($(ls -1 *_R1.fastq.gz))
read_2=($(echo "$read_1" | sed 's/_R1.fastq.gz/_R2.fastq.gz/'))
#contigs_fai=($(echo "${contigs_ref}.fai"))
base=($(echo "$contigs_ref" | sed 's/.fa//'))
outfile=($(echo "$contigs_ref" | sed 's/.fa/.out_JBAT/'))
path2juicer=(/home/zsmith10/software/yahs)
hic2contigs_bin=($(echo "$contigs_ref" | sed 's/_scaffolds_final.fa/.bin/'))
scaffolds_final_agp=($(echo "$contigs_ref" | sed 's/.fa/.agp/'))

echo "$contigs_ref"
echo "$contigs_fai"
echo "$hic2contigs_bin"
echo "$scaffolds_final_agp"

# Step 0 - Make chromosome size files
#awk '{print $1, $2}' $contig_fai > scaffolds_final.chrom.sizes

# Step 1
($path2juicer/juicer pre $hic2contigs_bin $scaffolds_final_agp $contigs_fai | sort -k2,2d -k6,6d -T ./ --parallel=30 -S32G | awk 'NF' > alignments_sorted.txt.part) && (mv alignments_s$

java -jar -Xmx32G $path2juicer/juicer_tools.1.9.9_jcuda.0.8.jar pre \
        alignments_sorted.txt \
        out.hic.part \
        scaffolds_final.chrom.sizes \
        && mv out.hic.part ${base}.hic

# Step 3
$path2juicer/juicer pre \
        -a -o \
        ${outfile} \
        $hic2contigs_bin \
        $scaffolds_final_agp \
        $contigs_fai \
        > ${outfile}.log 2>&1

## Step 4
(java -jar -Xmx32G $path2juicer/juicer_tools.1.9.9_jcuda.0.8.jar pre \
        ${outfile}.txt \
        ${outfile}.hic.part \
        <(cat ${outfile}.log  | grep PRE_C_SIZE | awk '{print $2" "$3}')) \
        && (mv ${outfile}.hic.part ${outfile}.hic)
```
```
bash 04_run_yahs_hic-maps.sh
```

</p>
</details>

***

<details><summary> 10. Juicebox </summary>
<p>
Directory: `Local Machine`

1. Here, we copied our assembly to our local desktop, manually corrected the assembly in JBAT, then copied the files back to Sphinx.

2. Thereafter, we corrected our assembly based on the manually curated assembly.
```
nano run_yahs_post-process.sh
```
```
eval "$(conda shell.bash hook)"
conda activate yahs

path2juicer=(/home/zsmith10/software/yahs)

#for draft_genome in *_filtered.fasta
#do
#       assembly=$(echo "$draft_genome" | sed 's/.p_ctg.fasta.cp_filtered.fasta.mt_filtered.fasta/.out_JBAT.review.assembly/')
#       agp=$(echo "$draft_genome" | sed 's/.p_ctg.fasta.cp_filtered.fasta.mt_filtered.fasta/_samtools_scaffolds_final.out_JBAT.liftover.agp/')
#       final_assembly=$(echo "$draft_genome" | sed 's/.p_ctg.fasta.cp_filtered.fasta.mt_filtered.fasta/_perturb_samtools_scaffolds_final.out_JBAT.review.assembly/')
#
#       $path2juicer/juicer post \
#               -o $final_assembly \
#               $assembly \
#               $agp \
#               $draft_genome
#done

$path2juicer/juicer post \
        -o Sassafras_v1.3_primary_perturb_with-organelles \
        Sassafras_v1.3_primary_perturb_scaffolds_final.out_JBAT.review.assembly \
        Sassafras_v1.3_primary_perturb_scaffolds_final.out_JBAT.liftover.agp \
        sassafrass_v1.2_combined-runs_4n_s45_915m_perturb-20-100k-0.25_3.24.24.hic.p_ctg.fasta

```
```
bash run_yahs_post-process.sh
```

</p>
</details>

***