### Setup

To run it on Isaac

```
Scratch directory : /lustre/isaac24/scratch/nghosh2
```
Login and change to the directory you want to be in. Make directory before that. Otherwise we have to move it to the directory later.

```
mkdir rawdata
cd rawdata
```

To connect to the Novogene server
```
sftp -P 3022 given link from company
Then password

ls
cd the_raw_data_folder(the directory)
```
To download the data: Connect the laptop with charger, so the screen doesn't turn black

```
get -r sample_name
get -r C_DPI1_R2
get -r C_DPI1_R3
get -r C_DPI2_R1
get -r C_DPI2_R2
get -r C_DPI2_R3
get -r G1_DPI1_R1
get -r G1_DPI1_R2
get -r G1_DPI1_R3
get -r G1_DPI2_R1
get -r G1_DPI2_R2
get -r G1_DPI2_R3
```
May be we have to close the terminal before starting again. May be it is to disconnect with them and to work on our own folder. Check again.

###Quality Control

To see what modules we have, make sure to use the newer version

```
Module ava
To load that module
Module load module-name
For quality check we use fastqc. So, 
Module load fastqc/0.11.9
```

Then fastqc /path to forward read /path to reverse read -o /path to output folder

```

fastqc /lustre/isaac24/scratch/nghosh2/RNASEQ/S2/S2_1.fq.gz /lustre/isaac24/scratch/nghosh2/RNASEQ/S1/S2_2.fq.gz -o /lustre/isaac24/scratch/nghosh2/RNASEQ
```

If there are low quality sequences. To trim the sequence

```
trimmomatic PE -phred33 \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12/S12_1.fq.gz \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12/S12_2.fq.gz \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12_1_paired.fq.gz \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12_1_unpaired.fq.gz \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12_2_paired.fq.gz \
> /lustre/isaac24/scratch/nghosh2/RNASEQ/S12_2_unpaired.fq.gz \
> LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```
Description of what's going on here:

Here Remove leading low quality or N bases (below quality 3) (LEADING:3)

Remove trailing low quality or N bases (below quality 3) (TRAILING:3)

Scan the read with a 4-base wide sliding window, cutting when the average quality per base drops below 15 (SLIDINGWINDOW:4:15)

Drop reads below the 36 bases long (MINLEN:36).

To ensure the quality of reads after trimming, use Fastqc again for the new paired files.

To ensure the quality of reads after trimming, use Fastqc again for the new paired files.
