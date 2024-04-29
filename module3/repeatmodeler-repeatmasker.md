# RepeatModeler and RepeatMasker

## Dependencies Needed
1. Prerequisites: Perl 5.8.0 or higher, Python 3.
2. Databases: [Dfam](https://dfam.org/home), [Repbase](https://www.girinst.org/repbase/)
3. Softwares: [Tandem Repeat Finder (TRF)](https://github.com/Benson-Genomics-Lab/TRF), [RECON](http://eddylab.org/software/recon/), [RMBlast](https://www.repeatmasker.org/rmblast/), [GenomeTools](https://genometools.org/), [LTR_retriever](https://github.com/oushujun/LTR_retriever), [MAFFT](https://mafft.cbrc.jp/alignment/software/), [CD-HIT](https://sites.google.com/view/cd-hit), [NINJA](https://github.com/TravisWheelerLab/NINJA)
4. Search Engine: We will use BLAST.
5. Core Softwares: [RepeatMasker](https://www.repeatmasker.org/RepeatMasker/), [RepeatModeler](https://www.repeatmasker.org/RepeatModeler/)


## Input Data

Use your best assembly produced by the Module 2 workflow.

``` bash
ln -s /pickett_sphinx/projects/EPP531_AGA/lyadav_EPPAGA/Syri/Redbud_Genome_Hap2.fasta .
```


## RepeatModeler
### Build a database

Create a database from your assembly that RepeatModeler can use. This step is pretty much just creating some BLAST database files, specifically the ones that RM expects.

``` bash
# if RepeatModeler isn't on path, add it
MODELER_DIR="/pickett_shared/software/RepeatModeler-2.0.3"
if ! [[ "$PATH" =~ "$MODELER_DIR" ]]; then
	PATH="${MODELER_DIR}:${PATH}"
fi

# load perl with spack
spack load /ajwoixl

# Create the database from the assembly
BuildDatabase -name Redbud -engine ncbi Redbud_Genome_Hap2.fasta
```

### Run RepeatModeler

Run RM on the database. This step will likely take a long time.

A note about the `-pa` arg: this arg defines the number of parallel jobs at the RM level. RM will call the other tools in parallel up to the count passed to -pa. When RM calls RMBlast, it will use 4 cores; and when RM calls ABBlast, it will use 1 core. So, the number of cores expected to be in use for value x passed to -pa is $`x * 4`$

``` bash
RepeatModeler -pa 3 -engine ncbi -database Redbud 2>&1 | tee 00_Redbud_repeatmodeler.log
```

*In the final, use the `-LTRStruct` flag to attempt to find LTR sequences as well.*


## RepeatMasker
### Merge repeat libraries

Concatenate the relevant libraries of repeats into one file for use in RepeatMasker

``` bash
RM_lib="/pickett_shared/software/RepeatMasker/Libraries"
cat "${RM_lib}/eudicotyledons-rm.fa \
"${RM_lib}/RMRB.fasta \
Redbud-families.fa > Redbud_totalRepeatLib.fa
```


### Run RepeatMasker

``` bash
# if RepeatMasker isn't on the path, add it
MASKER_DIR="/pickett_shared/software/RepeatMasker"
if ! [[ "$PATH" =~ "$MASKER_DIR" ]]; then
	PATH="${MASKER_DIR}:${PATH}"
fi
RepeatMasker -lib Redbud_totalRepeatLib.fa -e rmblast -pa 3 -nolow -xsmall -gff Redbud_Genome_Hap2.fasta &> RedBud_1.0.0_RMasker.out
```
