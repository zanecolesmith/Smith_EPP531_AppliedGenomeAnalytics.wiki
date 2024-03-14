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

</p>
</details>

***

<details><summary> 04. BUSCO: Diploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/04_busco_diploid`

1.

</p>
</details>

***

<details><summary> 04. BUSCO: Tetraploid </summary>
<p>

Directory: `/lustre/isaac/proj/UTK0032/EPP_531_AppliedGenomeAnalytics/analysis/04_busco_polyploid`

1.

</p>
</details>

***