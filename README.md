# Suite2P on HPC

This repository contains information on how to set up an analysis pipeline with Suite2P on Marvin.

## Setup Instructions

These instructions assume you have already:
- gained access to Marvin
- created SSH credentials (see https://wiki.hpc.uni-bonn.de/gaining_access)

### STEP 0: fill empty paths
In the config file fill in the missing paths according to your system. Additionally in the jobscript (jobscript_s2p_pj.sh) add your cluster group account.

### STEP 1: Initialize Anaconda in your Marvin home directory
Once logged into Marvin, perform the following three commands:

```module load Miniforge3``` (-> this is a free Anaconda clone)

```conda init``` (to initialize Anaconda)

```source ~/.bashrc``` (to tell the current bash terminal it should update to use Anaconda)

You should now see the typical conda (base) appear on the left of the current terminal line.

### STEP 2: Upload the jobscript, pipeline and config file to your Marvin home directory.
The next step is to copy the jobscript, the cluster entry point, and the two folders they read from (`src/` containing `s2p_nd2.py` and `parameters/` containing `config.yaml`) to the Marvin home directory.
1) Download the files from this repository and open a terminal in the `code/` directory.
2) Copy everything in one go — `src` and `parameters` are transferred as folders, so the structure on the cluster mirrors the repository:

```scp -r jobscript_s2p_pj.sh run_cluster.py src parameters [USERNAME]@marvin.hpc.uni-bonn.de:/home/[USERNAME]```

Now, ssh back into Marvin, check if the files are in your home directory (```ls -all```). You should see `jobscript_s2p_pj.sh`, `run_cluster.py`, `src/` and `parameters/` there.

### STEP 3: Install Suite2P in your Marvin home directory
To install Suite2P locally in your home directory you can now follow the instructions given by Suite2P (https://suite2p.readthedocs.io/en/latest/installation.html)

```conda create --name suite2p python=3.11```

```conda activate suite2p```

```python -m pip install suite2p```

Additionally you have to install the nd2 package for reading .nd2 files in the environment.
```pip install nd2```

### STEP 4: Create a workspace on the cluster to store your project data.
Still on the cluster, outside the environment create a workspace to put the imaging data that you want to analyse:

```ws_allocate NAME DURATION```

(for example: ```ws_allocate Suite2PAnalysis 90``` -> 90 means the workspace will be available for 90 days, then it will be automatically deleted. Don't worry, workspace durations can be extended and you can also just create new ones -> https://wiki.hpc.uni-bonn.de/en/marvin/workspaces)

### STEP 5: Copy the imaging files to Marvin.
For this you can use the file dataexchange.py 

### STEP 6: Run Suite2P
The SLURM job automatically picks only the session folders that do not have finished results yet (sessions with an existing suite2p/plane0/spks.npy are skipped, so previously analyzed sessions are never overwritten). Within the SLURM job the number #SBATCH --array has to be consistent with the number of these pending sessions. For example if you have 8 pending sessions on the cluster, #SBATCH --array has to be set to 0-7. To (re-)analyze an already analyzed session, delete its suite2p output folder and resubmit.
You can also adapt the job-name and account if needed.

To start the job, run the command from within the directory where the jobscript lives — i.e. the same directory that contains `parameters/` and `src/` (per STEP 2 this is your home directory). The jobscript resolves all paths (`parameters/config.yaml`, `run_cluster.py`, `dirs.txt`) relative to the current directory, so submitting it from anywhere else will fail:

```sbatch jobscript_s2p_pj.sh```

You should get the message that your SLURM job was submitted.
Once the slurm job is running, for each slurm job a log file is generated: ```logfiles/log_<jobid>.out```

You can also check the status of the jobs (multiple jobs because they are running in parallel) on the cluster by running:

```squeue --me```

### STEP 7: Copy the results to your local device.
For this you can use the dataexchange.py

## General Tips

### Clean up log files

Your home directory might get a bit cluttered if you do not delete the .out files after the jobs are done. Each file that you analyze will generate one of these, so they add up quickly.
To delete the files, run:

```rm logfiles/log_*```

This command will remove all log files from the ```logfiles/``` directory.

### Delete only the results from the cluster

To re-run the analysis for recordings that are still on the cluster, delete only their `suite2p` result folders — the raw recordings are kept. The path is your `cluster_data_path` from `parameters/config.yaml`:

```rm -r /lustre/scratch/data/<YOUR_WORKSPACE>/*/suite2p```

## Troubleshooting

### Config file not found on the cluster

If the job fails with an error about `config.yaml` not being found, or with `dirs.txt: Permission denied`, the job was submitted from the wrong directory. The jobscript uses relative paths, so it must be started from within the directory where it lives — the same directory that contains `parameters/` and `src/` (per STEP 2, your home directory). `cd` there and resubmit:

```bash
cd ~
sbatch jobscript_s2p_pj.sh
```

### ImportError: libxcb.so.1 / libGL.so.1: cannot open shared object file

These errors mean `opencv-python` (the GUI build) is installed but the cluster lacks X11/OpenGL system libraries. Suite2p runs headless, so use the headless OpenCV build instead:

```bash
conda activate suite2p
pip uninstall opencv-python opencv-python-headless -y
pip install opencv-python-headless
```

This is a one-time fix — the change persists in the conda environment. Do not add it to the job script.

### sbatch error: Batch script contains DOS line breaks (\r\n)

If you see this error when submitting the job:
```
sbatch: error: Batch script contains DOS line breaks (\r\n)
sbatch: error: instead of expected UNIX line breaks (\n).
```

The job script was saved with Windows line endings. Fix it on the cluster with:
```bash
sed -i 's/\r$//' jobscript_s2p_pj.sh
```
Then resubmit with `sbatch jobscript_s2p_pj.sh`.

### Crash during two-step registration (suite2p v1.1.0, local Windows env)

With `two_step_registration: true` in `parameters/config.yaml` (which requires `keep_movie_raw: true`), suite2p reads frames from the raw binary through a **read-only** memory map. When a bidirectional phase offset was estimated (`bidiphase` ≠ 0 in `reg_outputs.npy`), the in-place bidiphase correction then writes into that read-only memory and the process dies with a PyTorch warning followed by `Windows fatal exception: access violation` on CPU (CUDA is unaffected because it copies via `pin_memory`).

This is a bug in suite2p v1.1.0 (`registration/register.py`), and can be patched locally in the `suite2p` conda env by copying each batch slice before the torch conversion:

- line ~610 in `register_frames`: `frames = np.array(f_align_in[tstart : tend])`
- line ~750 in `shift_frames_and_write`: `frames = np.array(f_alt_in[tstart : tend])`

Registered results are identical with the patch. Note:
- The patch lives in site-packages and is **lost if suite2p is reinstalled/upgraded** — reapply the two lines above.
- The cluster env on Marvin would need the same patch before running with `two_step_registration: true`.
