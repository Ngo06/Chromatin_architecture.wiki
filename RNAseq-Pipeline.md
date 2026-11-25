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

### Quality Control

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


Results for fastqc. For this example the quality was good. So we didn't have to trim

```
C_DPI1_R1_1_fastqc.html  C_DPI1_R2_2_fastqc.html  C_DPI2_R1_1_fastqc.html  C_DPI2_R3_1_fastqc.html
C_DPI1_R1_1_fastqc.zip   C_DPI1_R2_2_fastqc.zip   C_DPI2_R1_1_fastqc.zip   C_DPI2_R3_1_fastqc.zip
C_DPI1_R1_2_fastqc.html  C_DPI1_R3_1_fastqc.html  C_DPI2_R2_1_fastqc.html  C_DPI2_R3_2_fastqc.html
C_DPI1_R1_2_fastqc.zip   C_DPI1_R3_1_fastqc.zip   C_DPI2_R2_1_fastqc.zip   C_DPI2_R3_2_fastqc.zip
C_DPI1_R2_1_fastqc.html  C_DPI1_R3_2_fastqc.html  C_DPI2_R2_2_fastqc.html
C_DPI1_R2_1_fastqc.zip   C_DPI1_R3_2_fastqc.zip   C_DPI2_R2_2_fastqc.zip
```

### Indexing Reference Genome

For soybean reference genome, I can try downloading by this way

```
For soybean data link, 
Old SoyBase -> DATA -> Glycine max datastore
for the gff file, go to following file direction and to get copy address type Control+click. Same for fna file follow the link for it.
```

wget the download address(check from SoyBase first for the address)

```
wget https://data.soybase.org/Glycine/max/annotations/Wm82.gnm4.ann1.T8TQ/glyma.Wm82.gnm4.ann1.T8TQ.gene_models_main.gff3.gz
```

Then unzip through files before using:

```
gunzip file name
Eg:
gunzip glyma.Wm82.gnm4.4PTR.genome_main.fna.gz
gunzip glyma.Wm82.gnm4.ann1.T8TQ.gene_models_main.gff3.gz
```

But for Soybean, the already used one in lab is preferred. Download that and take that to terminal

```
https://drive.google.com/file/d/12KBzmpLwmi5L-w_rEqEgy9zhMXMvtJTC/view?usp=drive_web
```
```
https://drive.google.com/file/d/1DAddN2XCN5DAvXD8NdkOYMX4YNlQVFxJ/view?usp=drive_web
```

Check the latest STAR in github
```
https://github.com/alexdobin/STAR
```

To index reference genome

```
vi star_index.sh
```

inside that

```
#!/bin/bash
#SBATCH -A ACF-UTK0011
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=24
#SBATCH --time=4:00:00
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH -e %j.err
#SBATCH -o %j.out

module load samtools/1.14

/lustre/isaac24/scratch/nghosh2/RNASEQ_IOWA/Reference_Genome/STAR-2.7.11b/STAR/source/STAR \
--runThreadN 5 \
--runMode genomeGenerate \
--genomeDir /lustre/isaac24/scratch/nghosh2/RNASEQ_IOWA/Reference_Genome/STAR_index \
--genomeFastaFiles /lustre/isaac24/scratch/nghosh2/RNASEQ_IOWA/Reference_Genome/glyma.Wm82.gnm4.4PTR.genome_main.fna \
--sjdbGTFfile /lustre/isaac24/scratch/nghosh2/RNASEQ_IOWA/Reference_Genome/completed_exon_model_with_genes.gtf \
--genomeSAindexNbases 13 \
--sjdbOverhang 125

```

To run
```
sbatch star_index.sh
```

To view the generated file after running

```
less star_index.sh
```

### Mapping to Reference Genome


