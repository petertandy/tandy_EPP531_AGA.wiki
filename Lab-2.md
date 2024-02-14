# Introduction of Command Line (2)

### 1. Download the Arabidopsis Genome.

```
wget https://www.arabidopsis.org/download_files/Genes/TAIR10_genome_release/TAIR10_chromosome_files/TAIR10_chr_all.fas.gz
```

### 2. Unzip/Decompress the file,

```
gunzip TAIR10_chr_all.fas.gz
```

### 3. See What the genome looks like.

```
less TAIR10_chr_all.fas
```

### 4. Count the number of chromosomes.

```
grep "^>" TAIR10_chr_all.fas | wc -l
# 7

# there are seven sequences but this genome should only have 5 chromosomes
# so we'll search for only the entries that start with "Chr" and a number
grep "^>Chr[0-9]" TAIR10_chr_all.fas | wc -l
# 5
```

### 5. Download and count the protein sequences.

```
wget https://www.arabidopsis.org/download_files/Sequences/Araport11_blastsets/Araport11_pep_20220914.gz
zcat Araport11_pep_20220914.gz | grep "^>" | wc -l
# 48274
```

## Introduction to Blast.

### 6. Loading the program "Blast"

```
spack load blast-plus
```

### Download the Zebrafish protein sequences.

```
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download
gzip -d zebrafish.1.protein.faa.gz
```

### 7. Make database for blast.

```
makeblastdb -dbtype prot -in zebrafish.1.protein.faa
```

### 8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database.

```
blastp -db zebrafish.1.protein.faa -query mgProteome.fasta -out zebra_vs_mg.txt
```

### 9. Discuss the results.

### 10. Run the same commands using program "Diamond".

```
mkdir diamond
cd diamond
cp ../zebrafish.1.protein.faa ./
cp ../Araport11_pep_20220914.gz
gunzip Araport11_pep_20220914.gz
spack load diamond@2.0.15
diamond makedb --db zebrafish --in zebrafish
diamond blastp --db zebrafish --query Araport11_pep_20220914 --out ara_vs_zebra.txt
```
