# Working with RNASeq data

## Setup

Make a folder, and make sure you have your data.

Here, some accessions from [NCBI](https://www.ncbi.nlm.nih.gov/) are downloaded using the [SRA Toolkit](https://github.com/ncbi/sra-tools).

``` bash
mkdir -p rnaseq/fastq
mkdir -p rnaseq/ref

cp /path/to/RepeatMaskerGenome/Redbud_Genome_Hap2.masked.fasta rnaseq/ref/

spack load sratoolkit
spack load parallel
cd rnaseq/fastq
ACC=( SRR10584713 SRR21411471 SRR21411472 )
parallel -j 3 'prefetch {} && fasterq dump {}' ::: ${ACC[@]}

# compress the fastq files to save some space
gzip *.fastq
```


## Use Star to index the masked genome from RepeatMasker

``` bash
spack load star

STAR --runThreadN 10 --runMode genomeGenerate --genomeDir ref --genomeSAindexNbases 13 --genomeFastaFiles ref/Redbud_Genome_Hap2.masked.fasta
```


## Map the RNASeq data using STAR

``` bash
ACC=( SRR10584713 SRR21411471 SRR21411472 )

for accession in ${ACC[@]}; do

STAR \
--runThreadN 10 \
--genomeDir ref \
--readFilesIn fastq/${accession}_1.fastq.gz fastq/${accession}_2.fastq.gz \
--readFilesCommand zcat \
--outFileNamePrefix redbud_hap2_rna_ \
--outSAMtype BAM SortedByCoordinate \
--outSAMstrandField intronMotif \
--limitBAMsortRAM 107374182400 \
&> star_hap2.out

done
```
