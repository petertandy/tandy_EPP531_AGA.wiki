# Gene Annotation with [BRAKER](https://github.com/Gaius-Augustus/BRAKER)

## Setup

Copy the masked genome fasta from RepeatMasker and the coordinate sorted bam from STAR into a new folder.

Also download the orthoDB protein database for plants.

``` bash
mkdir -p braker/braker_hap2
cp /path/to/masked_genome.fasta braker/
cp /path/to/star_coordsorted.bam braker/

wget -O Viridiplantae.fa.gz https://bioinf.uni-greifswald.de/bioinf/partitioned_odb11/Viridiplantae.fa.gz
gunzip Viridiplantae.fa.gz
```

Set some env for convenience.

``` bash
export BRAKER_SIF=/sphinx_local/images/braker3_latest.sif
export AUGUSTUS_CONFIG_PATH=~/miniconda3/envs/busco/config
```


## BRAKER

``` bash
singularity exec --cleanenv -B $PWD $BRAKER_SIF braker.pl \
--genome=masked_genome.fasta \
--bam=star_coordsorted.bam \
--prot_seq=Viridiplantae.fa \
--workingdir=braker_out \
--threads 20 \
--useexisting \
--gff3 \
--AUGUSTUS_CONFIG_PATH $AUGUSTUS_CONFIG_PATH \
--species=Ccanadensis
```

Glance at the stats in the resulting `braker.gff3`:

``` bash
cat braker.gff3 | awk '{a[$3]++}END{for(k in a){print k,a[k]}}'

# output will look like this:
# mRNA 23929
# exon 130072
# CDS 130072
# intron 106143
# gene 21339
# start_codon 23924
# stop_codon 23925
```

## Run BUSCO to assess the quality of the output

Use BUSCO on the `braker_out/braker.aa` file from the BRAKER output.

This is different than the BUSCO runs earlier in this workflow. This time, we're running on amino acid sequences, so we'll set `--mode protein`.

Go to the [BUSCO manual](https://busco.ezlab.org/busco_userguide.html) for finer details.

``` bash
conda activate busco # enter a conda env if that's your method for busco
busco -i braker_out/braker.aa -m protein -l fabales_odb10 -c 5 -o fabales_output
```

[Results Summary files Here](https://github.com/petertandy/tandy_EPP531_AGA/tree/06d847318d8c13668a1a2b27761e2a84e7c17011/Module-3%3A-Lab-3)

