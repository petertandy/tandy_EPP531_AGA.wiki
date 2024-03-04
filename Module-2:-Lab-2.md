2# Hifiasm Assembly 

## Sassafras Chromosome Number: 2n=48

## 1. Convert Hifiasm output to FASTA file

This oneliner changes graphical fasta simple fasta format

```
awk '/^S/{print ">"$2;$3}' Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fa
```

## 2. Generate stats for the Hifiasm assembly

We can use BBMap to create stats for our fasta files.

```
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta > Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt
```

[BBMap stats on the 30x downsampled data](https://github.com/petertandy/tandy_EPP531_AGA/blob/main/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.stats.txt)

## 3. Hifi and Hi-C Data
### Hi-C Data

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R1.fastq.gz .
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/Hi-C/results/salbidum01_1334140/Hi-C/salbidum01_1334141_S3HiC_R2.fastq.gz .
```

### 103x Hifi Data

```
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/sassafras/raw_data/PacBioHiFi/sassafras_samtools_HiFI_reads.fq .
```

## 4. Troubleshooting with (-s) and (--hg-size) [parameters](https://github.com/Lavadav/EPP531_AGA/wiki/Troubleshooting-Assignment)

```
/sphinx_local/software/hifiasm/hifiasm \
-o Sassafras_V1.0_with_Hi-C \
-t 2 \
-s 0.45 \
-u 0 \
--hg-size {1600,1700} \
--h1 salbidum01_1334141_S3HiC_R1.fastq.gz \
--h2 salbidum01_1334141_S3HiC_R2.fastq.gz \
sassafras_samtools_HiFI_reads.fq \
>& hifiasm_output.txt
```

## 5. Assignment for next week
Next Step is removal of Chloroplast and Mitochondria sequences. Sassafras has chloroplast genome but no mitochondria genome.
### Find the Mitochondrial genome for the closest relative of _Sassafras albidum_?

My first candidate pulled out of the metaphorical hat would be (_Cinnamomum camphora_)[https://www.ncbi.nlm.nih.gov/nuccore/PP098734.1].
Based on a quick search in the literature, genus _Sassafras_ appears to be more closely related to the genus _Cinnamomum_ members of the Laurales (Nie _et al._, 2007; Zhang _et al._, 2023).
- Nie, Ze-Long & Wen, Jun & Sun, Hang. (2007). Phylogeny and biogeography of Sassafras (Lauraceae) disjunct between eastern Asia and eastern North America. Plant Systematics and Evolution. 267. 191-203. 10.1007/s00606-007-0550-1. 
- Zhang Y, Zhou J, Tng DYP, Wang S, Wang Y, Peng Y, Liu H, Wang Z. Phylogeny and Systematics of Sassafras (Lauraceae), an Interesting Genus with Disjunct Distributions in Eastern North America and East Asia. Plants (Basel). 2023 Mar 22;12(6):1419. doi: 10.3390/plants12061419. PMID: 36987107; PMCID: PMC10058790.
