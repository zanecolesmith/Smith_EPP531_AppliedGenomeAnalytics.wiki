## Lab 

Directory: `/pickett_sphinx/projects/EPP531_AGA/zsmith10/Commandline_Lab`

1. Create a new screen named "LAB_1".
```
screen -S LAB_1
```

2. Create a new directory named "Commandline_Lab".
```
mkdir Commandline_Lab
```

3. Change into the directory you just created.
```
cd Commandline_Lab
```

4. Check the contents of the directory.
```
ls -lh Commandline_Lab
```

5. Make a text file named "Text_1.txt" and write "Welcome to Applied Genome Analytics" into it.
```
nano Text_1.txt
```

```
Welcome to Applied Genome Analytics
```

6. Save the file.
```
Keyboard Shortcut: Ctrl+X
Press Y for yes to save changes.
```

7. Rename the file to "Myfile_1.txt".
```
mv Text_1.txt Myfile_1.txt
```

8. Export the file from Sphinx to your Local computer.
* In a local terminal
```
cd downloads
scp 'zsmith10@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/zsmith10/Commandline_Lab/Myfile_1.txt' .
```

9. Delete the file "Myfile_1.txt".
* In Sphinx: 
```
rm Myfile_1.txt
```

10. Import the file "Myfile_1.txt" from local to Sphinx.
```
scp Myfile_1.txt 'zsmith10@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/zsmith10/Commandline_Lab/'
```

11. Download the data onto your computer. [Data](https://drive.google.com/drive/folders/16h_3oraFxa86hLOPIledpJvVLznD1qlj?usp=sharing)

* I downloaded a zip of all files and unzipped it in my Downloads directory.

12. Import the folder to the current working directory.

```
# Secure copy file
scp -r drive-download-20240207T201733Z-001 'zsmith10@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/zsmith10/Commandline_Lab/'

# Move files out of drive-download-20240207T201733Z-001 directory.
cd drive-download-20240207T201733Z-001
for file in *.*; do mv $file ..; done
cd ..

# Remove drive-download-20240207T201733Z-001 directory.
rm drive-download-20240207T201733Z-001
```

13. Count the number of files in the folder.
```
ls -lh .
```

14. Peek into the file named "mgGenes.txt".
```
less mgGenes.txt
```

15. Count the number of genes in the file "mgGenes.txt".
```
grep -c '_' mgGenes.txt
```

* Output: `525`


16. List the first 10 and last 10 lines of file "mgGenes.txt".
```
head -n 10 mgGenes.txt
tail -n 10 mgGenes.txt
```

17. Count the no. of genes on positive strand in "mgGenes.txt".
```
grep -c '+' mgGenes.txt
```
* Output: `299`

18. Count the no. of genes on negative strand in "mgGenes.txt"
```
grep -c '-' mgGenes.txt
```
* Output: `227`

19. Compare it to the number of gene.
```
x=$((227+299)); echo $x
# or 
let x=(227+299); echo $x

#Positive Strand Genes (227) + Negative Strand Genes (299) = 526
#Total Genes: 525
```
* We are 1 gene over.

20. Find the flaw.
```
# Some of the gene names include hyphens.

# To find them,
cut -f 5 mgGenes.txt | grep '-'
```
* Output: 
```
rpmG-2
polC-2
```

21. Edit the file "mgGenes.txt". in the text editor and repeat step 17 & 18 and count the number of genes again.
New gene names:
```
rpmG2
polC2
```

22. Extract the "+" genes excluding the gene names into new file "Plus_genes.txt".
```
cut -f 1-4 mgGenes.txt | grep '+' > Plus_genes.txt
```

23. Extract the "-" genes excluding the gene names into new file "Minus_genes.txt".
```
cut -f 1-4 mgGenes.txt | grep '-' > Minus_genes.txt
```

24. Count the number of genes again in both the files.
```
grep -c '+' Plus_genes.txt # 299
grep -c '-' Minus_genes.txt # 226
```

25. Extract line 250 from the file "mgGenes.txt".
```
head -n 250 mgGenes.txt | tail -n 1
```

26. Exit the screen.
```
#Keyboard command
Ctrl+a+d
```