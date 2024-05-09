# Redbud Assembly

## Quality Check, Coverage estimation, and Downsampling

### Methods

*QC methods go here*

The haploid genome size was estimated to be 364Mb, as provided by the [EPP 531 final exam materials](https://github.com/Lavadav/EPP531_AGA/wiki/Final-Exam).

The two HiFi samples contained X reads with an average read length of Y, and I reads with an average length of J, respectively. Using the formula $C = (R * L) / G$, where $C$ is the estimated coverage, $R$ is the number of reads in a sample, $L$ is the average length of the reads in a sample, and $G$ is the size of the genome.

According to Hifiasm best practices, 40x coverage is the ideal coverage for its algorithm. In order to match the recommended coverage, each sample was randomly downsampled to 40x coverage using seqtk vXYZ [1], using seqtk's "sample" tool.


### Results

*QC results go here*

The coverage of the two HiFi samples was determined to be 73x and 51x, respectively, and was reduced to approximately 40x.


### References

1. [Seqtk github](https://github.com/lh3/seqtk) (cite as accessing a website 5/7/24).


## Initial Assembly

### Methods
The downsampled data was initially assembled using Hifiasm vXYZ [1,2] using Hifi and HiC data together using the argument `--hg-size 364m`. This assembly is referred to as the "original" assembly in the results.

Because the Redbud is an outcrossing tree [5], a second assembly was performed just as in the original assembly with the addition of the argument `-s 0.25` in order to account for higher heterozygosity. This assembly is referred to as the "alternate" assembly in the results.

The quality of all generated assemblies was assessed using the BBMap script stats.sh [3].

The completeness of the assemblies was assessed using BUSCO 5.3.2 and the fabales_odb10 (eukaryota, 2024-01-08) database [4].


### Results

The following table details some of the information reported by BBMap stats.sh.

| Assembly | Haplotype | Contigs | Size (Mb) | L50 | N50 (Mb) |
| -------- | --------- | ------- | --------- | -------- | -------- |
| Original | 1 | 844 | 379.46 | 7 | 22.215 |
| Original | 2 | 110 | 349.628 | 6 | 25.719 |
| Alternate | 1 | 845 | 381.964 | 8 | 20.022 |
| Alternate | 2 | 108 | 347.014 | 6 | 25.719 |

Both assemblies resulted in lopsided haplotypes. The original assembly was chosen for further development over the alternate because the difference in the sizes between its haplotypes, a 29.832Mb difference, was smaller than the alternate assembly's haplotypes, a 34.95Mb difference.

For the original assembly's haplotype 1, BUSCO reported 95.2% completeness, 92.1% single copy genes, and 3.1% duplicated genes. For haplotype 2, BUSCO reported 95.3% completeness, 92.2% single copy genes, and 3.1% duplicated genes.

Haplotype 2 was chosen for further development because it of its slightly higher completeness score, a lower L50, and a higher N50 compared to haplotype 1.


### References
1. Cheng, H., Concepcion, G.T., Feng, X., Zhang, H., Li H. (2021) Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. Nat Methods, 18:170-175. https://doi.org/10.1038/s41592-020-01056-5

2. Cheng, H., Jarvis, E.D., Fedrigo, O., Koepfli, K.P., Urban, L., Gemmell, N.J., Li, H. (2022) Haplotype-resolved assembly of diploid genomes without parental data. Nature Biotechnology, 40:1332–1335. https://doi.org/10.1038/s41587-022-01261-x

3. [BBMap sourceforge](https://sourceforge.net/projects/bbmap/) (cite as accessing website 5/8/2024)

4. Mosè Manni, Matthew R Berkeley, Mathieu Seppey, Felipe A Simão, Evgeny M Zdobnov, BUSCO Update: Novel and Streamlined Workflows along with Broader and Deeper Phylogenetic Coverage for Scoring of Eukaryotic, Prokaryotic, and Viral Genomes, Molecular Biology and Evolution, Volume 38, Issue 10, October 2021, Pages 4647–4654, https://doi.org/10.1093/molbev/msab199

5. David J Roberts, Dennis J Werner, Phillip A Wadl, Robert N Trigiano, Inheritance and allelism of morphological traits in eastern redbud (Cercis canadensis L.), Horticulture Research, Volume 2, 2015, 15049, https://doi.org/10.1038/hortres.2015.49


## Removing Chloroplast and Mitochondrial DNA

### Methods
The _C. canadensis_ chloroplast DNA was obtained from GenBank (KF856619.1). The _C. canadensis_ mitochondrion DNA was obtained from GenBank (MN017226.1).

The chloroplast DNA sequences were used as a reference for mapping the assembled genome sequences with Minimap2 version XYZ using the `-x asm5` option [1]. A script written for Awk version XYZ [2] was used to identify contigs in the assembly that had over 90% of their content map to the chloroplast DNA. The sequences identified by the Awk script were then removed from the assembly using a script written for Python 3 [3].

The mitochondrial DNA sequences were removed using the same workflow as the chloroplast DNA removal.

The impact of the removal of the identified contigs on the quality of the assemblies was assessed using BBMap stats.sh and BUSCO as detailed in the Initial Assembly section.


### Results
Out of 110 contigs, 25 were identified as chloroplast DNA, and 5 contigs were identified as mitochondrial DNA. After removal of the identified contigs, the final contig count for the assembly was 80.

The genome size of the assembly was reduced from 349.628Mb to 347.711Mb, a reduction of 1.917Mb. Because the chloroplast genome size was 0.159Mb, and the mitochondrial genome was 0.349Mb, the expected reduction was 0.508Mb.

The BUSCO report showed 95.2% completeness, 92.2% single copy genes, and 3.1% duplicated genes, the same scores as before removal, indicating that the removal of the 30 contigs did not have a significant impact on the completeness of the genome.

Because there was a discrepancy in the expected and actually removed amount of bases while retaining the same high completeness score, it is possible that there may have been several falsely duplicated contigs being assembled from the organellar DNA.


### References

1. Heng Li, Minimap2: pairwise alignment for nucleotide sequences, Bioinformatics, Volume 34, Issue 18, September 2018, Pages 3094–3100, https://doi.org/10.1093/bioinformatics/bty191

2. Aho, A. V., Kernighan, B. W., & Weinberger, P. J. (1979). Awk — a pattern scanning and processing language. Software: Practice and Experience, 9(4), 267-279. https://doi.org/10.1002/spe.4380090403

3. Van Rossum, G., & Drake, F. L. (2009). Python 3 Reference Manual. Scotts Valley, CA: CreateSpace.


## Building Scaffolds

### Methods


### Results


### References
