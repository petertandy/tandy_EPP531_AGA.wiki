2# Hifiasm Assembly

## Sassafras Chromosome Number: 2n=48

## 1. Convert Hifiasm output to FASTA file

This oneliner changes graphical fasta simple fasta format. We will do it with both haplotypes.

```
# haplotype 1
awk '/^S/{print ">"$2;$3}' Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_80X.hic.hap1.p_ctg.fa

# haplotype 2
awk '/^S/{print ">"$2;$3}' Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_80X.hic.hap2.p_ctg.fa
```

## 2. Generate stats for the Hifiasm assembly

We can use BBMap to create stats for our fasta files.

```
# haplotype 1
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=Sassafras_V1.0_with_Hi-C_30X.hic.hap1.p_ctg.fasta > Sassafras_V1.0_with_Hi-C_80X.hic.hap1.p_ctg.stats.txt

# haplotype 2
/sphinx_local/software/bbmap/stats.sh -Xmx10g in=Sassafras_V1.0_with_Hi-C_30X.hic.hap2.p_ctg.fasta > Sassafras_V1.0_with_Hi-C_80X.hic.hap2.p_ctg.stats.txt
```

###BBMap stats
[80x, 0.4, 1700](https://github.com/petertandy/tandy_EPP531_AGA/blob/main/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic_hap1.p_ctg.stats.txt)
[80x, 0.45, 1700](https://github.com/petertandy/tandy_EPP531_AGA/blob/main/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap1.p_ctg.stats.txt)
[80x, 0.5, 1700](https://github.com/petertandy/tandy_EPP531_AGA/blob/main/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.5_group.hic_hap1.p_ctg.stats.txt)
