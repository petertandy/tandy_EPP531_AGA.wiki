# Hifiasm Assembly

## 1. Convert Hifiasm output to FASTA file

This oneliner converts the Graphical Fragment Assembly file to FASTA file format:

```
awk '/^S/ {print ">"$2; print $3 }' graphical_in.gfa > fasta_out.fa
```

`/^S/` defines where awk will perform the script with a regex match. In this case, only lines that start with `S`.
Then, it prints a `>` character, and then prints the second string of the matched line (the set of characters after the first whitespace).
In this case, that will be the name of the read. Then it will print the third string on a new line (the nucleotides).
This will occur for all lines starting with `S`, producing a typical FASTA format file.

We will do this with both haplotype files produced by hifiasm.

```
# haplotype 1
awk '/^S/ { print ">"$2; print $3 }' Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap1.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap1.p_ctg.fa

# haplotype 2
awk '/^S/ { print ">"$2; print $3 }' Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.gfa > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.fa
```

We do this for all three sets of data we are testing, the 0.4, 0.45, and 0.5 identity thresholds for removing duplicates.
For brevity, those commands are not shown here.


## 2. Generate stats for the Hifiasm assembly

We can use BBMap to create stats for our fasta files. Make sure to use the `-Xmx10G` option.
This gives Java permission to allocate more heap memory up to 10 gigabytes, which it will need to run this script.

```
# haplotype 1
/sphinx_local/software/bbmap/stats.sh -Xmx10G in=Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap1.p_ctg.fa > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap1.p_ctg.stats.sh

# haplotype 2
/sphinx_local/software/bbmap/stats.sh -Xmx10G in=Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.fa > Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.stats.sh
```


### BBMap stats

The stats below are from assemblies that are 80x coverage, and using an estimated genome size parameter of 1700m.


#### 0.4

[Hap1](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap1.p_ctg.stats.txt)

[Hap2](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.4_group.hic.hap2.p_ctg.stats.txt)


#### 0.45

[Hap1](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap1.p_ctg.stats.txt)

[Hap2](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.45_group.hic_hap2.p_ctg.stats.txt)


#### 0.5

[Hap1](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.5_group.hic.hap1.p_ctg.stats.txt)

[Hap2](https://github.com/petertandy/tandy_EPP531_AGA/blob/05662092e75a7b2f08194655c6d8b14962102b66/Module-2%3A-Lab-2/Sassafras_V1.0_with_Hi-C_1700_0.5_group.hic.hap2.p_ctg.stats.txt)
