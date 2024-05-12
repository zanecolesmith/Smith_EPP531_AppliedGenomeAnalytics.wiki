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

2. 

</details>
</p>

***

<details><summary> 02. Flye: Assembly </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/02_flye`

## Flye


</details>
</p>

***

<details><summary> 03. Compleasm: Reimplementation of BUSCO </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/03_compleasm`

## Compleasm


</details>
</p>

***

<details><summary> 04. FCS-GX: NCBI Contaminant Screen </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/04_fcs-gx`


## FCS-GX


</details>
</p>

***

<details><summary> 05. FCS-adaptor </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/05_fcs-adaptor`


## FCS-adaptor


</details>
</p>

***

<details><summary> 06. Organelle Removal </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/06_remove-organelles`

## Organelle Removal


</details>
</p>

***

<details><summary> 07. RagTag: Scaffolding to _Camellia sinensis_ </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/07_ragtag`

## RagTag


</details>
</p>

***

<details><summary> 08. SyRI & plotsr Synteny Analysis </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/08_syri`

## SyRI


</details>
</p>

***

<details><summary> 09. Final Genome Statistics </summary>
<p>

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/franklinia/analysis/09_final_stats`

## Final Genome Statistics


</details>
</p>

***