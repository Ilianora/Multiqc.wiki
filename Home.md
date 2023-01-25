Running multiqc on data dropped from ISAAC

Once you're logged into ISAAC, navigate to where your `pwd` output is `/lustre/isaac/proj/UTK0204/230120_A01770_0024_BHVMNKDRX2/fastq.365471/UTK_tault1_Beever_TSeay_20230120/`.

If you type `ls` here, it should display all the .fastq files.

# Run fastqc

My understanding is that multiqc has to aggregate the outputs from the fastqc run, not sure if this is true or not but it's just what I've done.

We're going to create an `sbatch` submission. Unlike centaur/sphinx, we cannot run code on the login node (which is just typing in the command line). So, we'll do the following:

```
cd ../
mkdir 1_fastqc
cd 1_fastqc
ln -s ../UTK_tault1_Beever_TSeay_20230120/*.fastq.gz .
```

This should soft/symbolic link all the files into your directory called 1_fastqc. This will help make sure we never make changes to the original data and screw something up. Check that all the files moved over and are blue by doing `ls`.

```
touch fastqc.sh
nano fastqc.sh
```

This will pull you into a file called fastqc.sh. We are going to copy-paste the following into this empty file:

```
#!/bin/bash
#SBATCH -J seay_fastqc
#SBATCH -A ISAAC-UTK0204
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH --partition=condo-ut-genomics
#SBATCH --qos=genomics
#SBATCH --time=05:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=tault1@utk.edu

module load fastqc
fastqc -t 2 *.fastq.gz
```

To exit from this file, use `ctrl + x` and then select `y` to save the file. Now, it will return you back to the directory where this file is located. You can check by typing `ls` and see that you'll have all the files and then a file called `fastqc.sh`. 

Now, type:

```
sbatch fastqc.sh
```

It will begin running fastqc on your files. You can check how it's going by typing `ls` and watching the progression, or by typing `squeue -u tault1` which will display empty if your task failed OR show you the time in progress. You will get an email saying it began and if it failed/completed. Once you receive the complete email, you should have a .html file for each sample.

# Run multiqc 

First, we'll have to install multiqc because it's not on the servers.

```
pip install multiqc 
```

Test that this worked by calling the help documentation.

```
multiqc --help
```

If that pulled up the help documentation, you're good to go. Ok. Now, navigate to the directory that contains all the .html files. Because we can't work on the login node, we'll have to make another sbatch file.

```
touch multiqc.sh
nano multiqc.sh
```

The following information will go into your multiqc.sh (keep in mind my following code does not produce an interactive multiqc plot):

```
#!/bin/bash
#SBATCH -J seay_multiqc
#SBATCH -A ISAAC-UTK0171
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH --partition=condo-trowan1
#SBATCH --qos=condo
#SBATCH --time=05:00:00
#SBATCH --error=job.e%J
#SBATCH --output=job.o%J
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=tault1@utk.edu

multiqc .
```

Now, you'll have a file called `multiqc_report.html`. We can `scp` this to our computers. Open Terminal (Mac)/Command Prompt (Windows) on your own computer. 

# Running trimmomatic

Trimmomatic is already a package available on ISAAC. You can check it by typing:

```
module load trimmomatic
trimmomatic -version
```

I suggest making a new directory for the trimming. Check that your `pwd` puts you in the directory where you already have a directory named 1_fastqc.

```
mkdir 2_trimming
cd 2_trimming
```

Soft/symbolic link the files over.

```
ln -s ../UTK_tault1_Beever_TSeay_20230120/*.fastq.gz .
```

Make the script.

```
touch trimming.sh
nano trimming.sh
```

The code below is what can go into that file. You can look through our code and see what works best for you.

Maddie's version: 

I don't have any quality clipping in mine because I was testing the adapter removal. So, if you decide to do it my way, you may want to include the sliding window, head crop, etc. I installed ISAAC locally, so it's a little different in comparison. 

```
#!/bin/bash
#SBATCH -J removeadapters_mh
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH -A ACF-UTK0171
#SBATCH --qos=genomics
#SBATCH --partition=condo-ut-genomics
#SBATCH -t 48:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=mhennige@vols.utk.edu

module load trimmomatic
trimmomatic -version

for i in $(find -L ./ -type f -name "*.fastq.gz" | while read F; do basename $F | rev | cut -c 25- | rev; done | sort | uniq)
do
echo $i
java -jar /lustre/isaac/proj/UTK0171/mhennige/rnaseq_analysis/3_trimming/trimmomatic/Trimmomatic-0.39/trimmomatic-0.39.jar \
    PE \
    -phred33 \
    -trimlog ${i}_trimlog.txt \
    -summary ${i}_trimsummary.txt \
    ${i}_ME_L001_R1_001.fastq.gz ${i}_ME_L001_R2_001.fastq.gz \
    ${i}_R1_paired.fastq.gz ${i}_R1_unpaired.fastq.gz ${i}_R2_paired.fastq.gz ${i}_R2_unpaired.fastq.gz \
    ILLUMINACLIP:trimmomatic/Trimmomatic-0.39/adapters/TruSeq3-PE-2.fa:2:30:7 \
    MINLEN:15
done
```

Leif's way:

Leif put his adapters into a file where he was running his trimming, and called it 'adapters.fa'. He also specified some other trimming parameters. He ran his using the trimmomatic available on ISAAC.

```
#!/bin/bash
#SBATCH -J trim
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH -A ISAAC-UTK0204
#SBATCH -p condo-ut-genomics
#SBATCH -q genomics
#SBATCH -t 48:00:00

module load trimmomatic

for file in ../merged_raw/Leif_20221108_5*R1.fastq.gz
do
ID=$( basename $file | sed 's/_R1.fastq.gz//g')
trimmomatic PE -threads 6 -summary $ID'stats'.txt ../merged_raw/$ID'_R1.fastq.gz' ../merged_raw/$ID'_R2.fastq.gz' -baseout $ID'trimmed.fastq'.gz \
ILLUMINACLIP:adapters.fa:2:30:7 HEADCROP:2 SLIDINGWINDOW:13:28 MINLEN:73

done
```
## Trimmomatic error

To test how the for loop creates the basename (variable called ID here), we can run a for loop in the login node that'll just spit out file names.

```
for file in *R1_001.fastq.gz
do
ID=$( basename $file | sed 's/_R1.fastq.gz//g')
echo $ID
done
```

Theoretically, this should spit out only the beginnings of your sample names so that we know it's inputting correctly. It should return names like "H5Rowan_Beever20230120_S352_L002" and nothing else. 

If this works, then we can try to fix the for loop. Let's edit the file to look something like this (although you can edit your filtering parameters again for whatever you had it set at):

```
#!/bin/bash
#SBATCH -J trim
#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH -A ISAAC-UTK0204
#SBATCH -p condo-ut-genomics
#SBATCH -q genomics
#SBATCH -t 48:00:00

module load trimmomatic

for file in *R1_001.fastq.gz
do
ID=$( basename $file | sed 's/_R1_001.fastq.gz//g')
trimmomatic PE -threads 6 -summary ${ID}_stats.txt ${ID}_R1_001.fastq.gz ${ID}_R2_001.fastq.gz -baseout ${ID}_trimmed.fastq.gz \
ILLUMINACLIP:adapters.fa:2:30:7 HEADCROP:2 SLIDINGWINDOW:13:28 MINLEN:73

done
```