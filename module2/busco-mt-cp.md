# BUSCO Analysis

BUSCO [Slides](https://docs.google.com/presentation/d/1afYRKdutXpOfN3kmAaoKp_Og9Gvs38PZ3p2UXhvOrb0/edit?usp=sharing)


## Preparation

Make a folder and copy (or move) the data to that folder

```
mkdir busco
cd busco
cp path/to/alignment.fa .
```

## Run BUSCO

```
singularity exec -B $PWD /sphinx_local/images/ezlabgva-busco-v5.6.1_cv1.img busco -i alignment.fasta -m genome -l embryophyta -c 5 -o busco_results
```

# Remove the Chloroplast and Mitochondrion genomes

## Preparation

Create a folder and enter it. Link, copy, or move the same assembly from above to a convenient location. Make sure that minimap2 is loaded.

```
mkdir MT_CP_removal
cd MT_CP_removal

ln -s path/to/assembly.fa .

spack load minimap2
```

## Removing the Chloroplast genome

### Mapping

Map the assembly to the chloroplast genome with [minimap2](https://doi.org/10.1093/bioinformatics/bty191).

``` bash
minimap2 -t 5 -x asm5 Chloroplast_genome.fasta assembly.fa > alignment.paf
```

### Identifying regions to remove

We're extracting the name of a particular region that was mapped as well as assessing the length of the match, requiring that the match has over 90% coverage.

``` bash
awk 'BEGIN{FS="\t"; OFS="\t"} {if (!qlen[$1]) {qlen[$1]=$2}; sum[$1]+=$11} END{for (qname in sum) {if (sum[qname] > (qlen[qname] * 0.9)) {print qname,qlen[qname],sum[qname]}}}' alignment.paf | sort -k 1 > alignment.list
```

### Removing the regions

Make sure to be in an env with the Python package `biopython` installed when you run `remove_contigs_by_name.py`.

``` bash
cp /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Busco/remove_contigs_by_name.py .
python remove_contigs_by_name.py Alignment_list.txt assembly.fasta
mv assembly.fasta assembly-CP_filtered.fasta
```

## Removing the Mitochondrion genome

Removing the MT sequences is the same as removing the chloroplast, just repeat the process using the `assembly-CP_filtered.fasta` file from the previous step instead of the base genome.

