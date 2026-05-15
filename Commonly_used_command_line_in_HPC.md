## who
In Linux, the `who` command is used to display information about the users currently logged into the system. It provides details such as the username, terminal, login time, and possibly the machine's IP address or hostname if the user logged in remotely.

## ln 软链接
`ln -sr ../../../YANG_LAB_Genomic_Data/PR001558_YANT_scRNA/ ./raw_data`

## ssh  access to HPC from terminal
`ssh ye.liu@access.hpc.vai.org`

`qsub -I -l walltime=20:00:00 -l nodes=1:ppn=28` ### run an interactive node--old pbs no need now.

`srun -n 8 --time=2:00:00 --pty bash -i` # run an interactive node

`squeue -u ye.liu --format="%.10i %.10P %.40j %.10u %.5T %.10M %.5D %R"` # show the NAME in full length 

## load module
use this e.g. to search the tool, `module av -w 1 bbc2 2>&1| grep 'fastqc'`,
then load it, `module load # bbc2/samtools/samtools-1.17`.

## run a R script 
` Rscript /home/ye.liu/yang-secondary/ye/project/export_upregulated_TE.R` # example