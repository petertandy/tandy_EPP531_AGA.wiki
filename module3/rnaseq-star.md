# Working with RNASeq data

## Setup

Make a folder, and make sure you have your data. Here, some accessions from [NCBI](https://www.ncbi.nlm.nih.gov/) are downloaded using the [SRA Toolkit](https://github.com/ncbi/sra-tools).

``` bash
mkdir -p rnaseq/fastq
mkdir -p rnaseq/ref

cp /path/to/RepeatMaskerGenome/Redbud_Genome_Hap2.masked.fasta rnaseq/ref/

spack load sratoolkit
spack load parallel
cd rnaseq/fastq
ACC=( SRR10584713 SRR21411471 SRR21411472 )
parallel -j 3 'prefetch {} && fasterq dump {}' ::: ${ACC[@]}
```

## Use Star to index the masked genome from RepeatMasker

``` bash
spack load star

STAR --runThreadN 10 --runMode genomeGenerate --genomeDir ref --genomeSAindexNbases 13 --genomeFastaFiles ref/Redbud_Genome_Hap2.masked.fasta
```
