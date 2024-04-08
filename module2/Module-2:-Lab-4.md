## Scaffolding with Juicer

Juicer requires a certain directory structure. Here, we will use the new folder `juicer` as the top-level folder for our Juicer run.

We want the project folder to look something like this:

- juicer/
	- references/
		- reference_mt_cp_filtered.fasta
	- restriction_sites/
	- fastq/
		- HiC_R1.fastq
		- HiC_R2.fastq

``` bash
mkdir juicer
cd juicer

mkdir references
ln -s path/to/sassafrass_hap1.p_ctg.fasta references/

mkdir restriction_sites

mkdir fastq
ln -s path/to/HiC_R1.fastq fastq/
ln -s path/to/HiC_R2.fastq fastq/
```


We need some files that define the restriction sites for Juicer. We will use a script provided by Juicer and an awk script to create them.

``` bash
cd restriction_sites
python /pickett_shared/software/juicer-1.6/misc/generate_site_positions.py DpnII reference_mt_cp_filtered ../references/reference_mt_cp_filtered.fasta
awk 'BEGIN{OFS="\t"}{print $1, $NF}' reference_mt_cp_filtered_DpnII.txt > reference_mt_cp_filtered_DpnII.chrom.sizes
```


Finally, we run Juicer.

``` bash
bash /pickett_shared/software/juicer-1.6/CPU/juicer.sh \
        -g reference_mt_cp_filtered \
        -D /pickett_shared/software/juicer-1.6/CPU \
        -t 10 \
        -d path/to/toplevel/juicer \
        -z references/reference_mt_cp_filtered.fasta \
        -p restriction_sites/reference_mt_cp_filtered_DpnII.chrom.sizes \
        -y restriction_sites/reference_mt_cp_filtered_DpnII.txt
```

Juicer will create a folder called `alignments` in our top-level folder, and it will save the output scaffolds there.
