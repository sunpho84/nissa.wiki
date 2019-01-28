Script example on SKL

```
#!/bin/bash

#SBATCH --partition=skl_usr_prod
#SBATCH --time= PUT_HERE_THE_TIME
#SBATCH -N PUT_HERE_NODES -n PUT_HERE_NCORES  # max 48 per node
#SBATCH --exclusive
#SBATCH -o PUT_HERE_JOB_NAME.%j
#SBATCH --account=INF18_lqcd123_1 # or INF19_lqcd123_0 or INF19_npqcd_0
#SBATCH -J PUT_HERE_JOB_NAME

export OMP_NUM_THREADS= PUT_HERE_NTHREADS
export KMP_AFFINITY=scatter

export I_MPI_JOB_RESPECT_PROCESS_PLACEMENT=disable
export HFI_NO_CPUAFFINITY=1
export I_MPI_HYDRA_ENV=all
export I_MPI_FABRICS=shm:tmi
export I_MPI_PIN=1

rm -fr stop restart

mpirun -n $SLURM_NTASKS  $HOME/programs/build/bin/PUT_HERE_PROGRAM_NAME PUT_HERE_PARAMETERS (e.g. input)
```

- Submit with `sbatch scr.sh`

- Delete the job with `scancel scr.sh`

- Check the jobs with `squeue -u $USER`