### 1. Create a new screen named "LAB_1".

```
screen -S LAB_1
```

### 2. Create a new directory named "Commandline_Lab".

```
mkdir Commandline_Lab
```

### 3. Change into the directory you just created.

```
cd Commandline_Lab
```

### 4. Check the contents of the directory.

```
ls -lAhF
```

### 5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.

```
echo "Welcome to Applied Genome Analytics" > Text_1.txt
```

### 6. Save the file.

No need with the approach shown in 5.
If you are using nano, press ctrl-x to save and quit.
If you are using vim, exit insert mode if you are still in insert mode with escape, then type the Ex command :wq to **w**rite the file to disk and **q**uit.

### 7. Rename the file to "Myfile_1.txt".

```
mv Text_1.txt Myfile_1.txt
```

### 8. Export the file from Sphinx to your Local computer.

```
scp Myfile_1.txt <my computer's address:/path/to/Myfile_1.txt">
```

### 9. Delete the file "Myfile_1.txt".

```
rm Myfile_1.txt
```

### 10. Import the file "Myfile_1.txt" from local to Sphinx.

```
scp <my computer's address:/path/to/Myfile_1.txt> ptandy@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/ptandy/Commandline_Lab/
```

### 11. Download the data onto your computer.

Files were downloaded from the provided google drive link and TARed together for convenience.

### 12. Import the folder to the current working directory.	
	
```
scp <my computer's address:/path/to/data_folder> ptandy@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/ptandy/Commandline_Lab/
tar -xvf data_folder
```

### 13. count the number of files in the folder.

```
echo "Files in ./data/: $(( $(ls -lA ./data | wc -l) - 1))"
# Files in ./data/: 3
```
	
### 14. Peek into the file named "mgGenes.txt".

```
less mgGenes.txt
```

### 15. Count the number of genes in the file "mgGenes.txt".

```
wc -l mgGenes.txt
# 525 mgGenes.txt
```

### 16. List the first 10 and last 10 lines of file "mgGenes.txt".

```
head mgGenes.txt
# MG_001  686     1828    +       dnaN
# MG_002  1828    2760    +
# MG_003  2845    4797    +       gyrB
# MG_004  4812    7322    +       gyrA
# MG_005  7294    8547    +       serS
# MG_006  8551    9183    +       tmk
# MG_007  9156    9920    +
# MG_008  9923    11251   +
# MG_009  11251   12039   +
# MG_010  12068   12724   +

tail mgGenes.txt
# MG_462  566186  567640  -       gltX
# MG_463  567627  568406  -
# MG_464  568399  569556  -
# MG_465  569528  569914  -       rnpA
# MG_466  569883  570029  -       rpL34
# MG_467  570055  570990  -
# MG_468  570994  576345  -
# MG_526  576351  577205  -
# MG_469  577268  578581  -
# MG_470  579224  580033  -
```

### 17. Count the no. of genes on positive strand in "mgGenes.txt".

Column 4 has the strand info.

```
cut -f 4 mgGenes.txt | grep "+" | wc -l
# 299
```

### 18. Count the no. of genes on negative strand in "mgGenes.txt".

```
cut -f 4 mgGenes.txt | grep "-" | wc -l
# 226
```

### 19. Compare it to the number of gene.

```
echo "Number of genes: $(cat mgGenes.txt | wc -l)"
# Number of genes: 525
echo "plus: $(cut -f 4 mgGenes.txt | grep '+' | wc -l)"
# plus: 299
echo "minus: $(cut -f 4 mgGenes.txt | grep '-' | wc -l)"
# minus: 226
```

### 20. Find the flaw.

If you naively count the "-"s in any field, you will count one of the plus strand genes as a minus strand gene.

### 21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.

Edited 56 lines 228. Now the naive approach also counts 226 minus genes, 525 total genes.

### 22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".

```
grep "+" mgGenes.txt > Plus_genes.txt
```

### 23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".

```
grep "-" mgGenes.txt | cut -f 2- > Minus_genes.txt
```

### 24. Count the number of genes again in both the files.

The files are cleaned now, so we just count the lines.

```
wc -l Plus_genes.txt
# 299 Plus_genes.txt

wc -l Minus_genes.txt
# 226 Minus_genes.txt
```

### 25. Extract line 250 from the file "mgGenes.txt".

```
sed '250!d' mgGenes.txt
# MG_228  274653  275135  +       dhfR
```

### 26. Exit the screen.

Press ctrl-a+d to detach from the screen. Or ctrl-d to terminate the screen.
