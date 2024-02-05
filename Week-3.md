
## Week 3


<details><summary> Exercise 1 - 2.5.24 </summary>
<p>

1. First, I downloaded the two files.
* File 1: https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing
* File 2: https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing

2. Next, I secure copied them my project directory in Sphinx.
```
cd downloads
scp Fasta*.txt.txt 'zsmith10@sphinx.ag.utk.edu:/pickett_sphinx/projects/EPP531_AGA/zsmith10'
```

3. Then, I made a new directory named Exercise_1, moved the files into it, and changed into the new directory.
```
mkdir Exercise_1
mv *txt Exercise_1
cd Exercise_1
```

4. To count the files, I created a script to list the files and pipe them into a line count command.
```
nano count_files.sh
```
```
ls *txt | wc -l
```
```
bash count_files.sh
```

</p>
</details>

***



