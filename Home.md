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

The following information will go into your multiqc.sh:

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

