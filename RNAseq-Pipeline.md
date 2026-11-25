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


