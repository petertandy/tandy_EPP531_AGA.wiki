# 3D-DNA


## Setup

Make sure 3D-DNA is available on your system. Obtain it [here](https://github.com/aidenlab/3d-dna).

``` bash
# create a directory for the project, and copy your relevant juicer results
mkdir 3ddna
cp path/to/juicer/aligned/merged_nodups.txt 3ddna/
cp path/to/juicer/references/reference.fasta 3ddna/

# make sure you have access to GNU Parallel
spack load parallel
```

## Run 3D-DNA

In the new `3ddna/` folder, run the [run-asm-pipeline.sh](https://github.com/aidenlab/3d-dna/blob/bdb5504cb9cf33c81ce458ff85e598f5de6ebd89/run-asm-pipeline.sh) script.

``` bash
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline.sh reference.fasta merged_nodups.txt
```


## Finalize the 3D-DNA analysis

``` bash
bash /pickett_shared/software/3d-dna-201008/finalize/finalize-output-w-stats.sh \
        -c 12 \
        -s 15000 \
        -l Your_Assembly \
        Your_Assembly.final.cprops \
        Your_Assembly.final.asm \
        Your_Assembly.final.fasta \
        final \
        &> Your_Assembly.3d_dna_final.out
```


## Juicebox corrections

Download and set up [Juicebox](https://github.com/aidenlab/Juicebox). [Juicebox Tutorial Video](https://www.youtube.com/watch?v=Nj7RhQZHM18).

Correct any apparent issues with the assembly using Juicebox, then generate a corrected assembly.

``` bash
bash /pickett_shared/software/3d-dna-201008/run-asm-pipeline-post-review.sh -r Your_Assembly.final.review.assembly Your_Assembly.fasta merged_nodups.txt
```

Rerun 3D-DNA with your new `merged_nodups.txt` from this step, visualize and edit with Juicebox again as needed, and repeat until satisfied.


## Assessing Completeness

Run BUSCO on your new Genome Assembly



## Comparing genomes with SyRi

Make a directory for SyRi.

``` bash
mkdir Syri
```

Soft link your assembly.

``` bash
ln -s path/to/hap?_subset_9.fasta .
```


Align the two haplotype sequences using minimap2.

``` bash
minimap2 -ax asm5 -t 5 hap1_subset_9.fa hap1_subset_9.fa > hap1-vs-hap2.sam
```


Convert SAM to BAM

``` bash
samtools view -O BAM -o Dogwood_hap1-vs-hap2.bam  hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
```


Run SyRi

``` bash
singularity exec -B $PWD /sphinx_local/images/syri_1.6.3--py38hdbdd923_2.sif syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
```


Make a text file that defines the segments for the visualization

`genomes.txt`
``` text
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```


Create your figure with plotsr

``` bash
conda create -n plotsr
conda activate plotsr
conda install bioconda::plotsr
```

``` bash
plotsr --sr syri.out --genomes genomes.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

conda deactivate
```
