> [!NOTE]
> **Audience**: First-time HPC users with a basic grasp of HPC + Linux.

# Before you start

## Learning goals

- **SSH** into the cluster using SSH keys.
- Use **OnDemand** to open a Desktop session and an interactive shell.
- Navigate Linux filesystem and use basic commands (`pwd`, `ls`, `cd`, `cp`, `mv`).
- Transfer files to/from the cluster using **scp** and via **OnDemand**.
- Edit files using **vim** (insert mode, save/quit).
- Use the **module system** to load software (e.g., `ncview`) and view a NetCDF file via X/OnDemand.
- Run jobs with **SLURM**: interactive + batch jobs.
- Understand **credit accounts** and check balance with `sam-balance`.
- Configure **VS Code Remote SSH** and use **GitHub Copilot** to edit code directly on the cluster.

## Prerequisites

- **VSC account**: If needed, request a [VSC-account](https://docs.vscentrum.be/accounts/vsc_account.html).
- If you are completely new to HPC and Linux, it is recommended to first follow the [Linux-intro training](https://hpcleuven.github.io/Linux-intro) and [HPC-intro training](https://hpcleuven.github.io/HPC-intro). Have a look at the [training schedule](https://www.vscentrum.be/vsctraining).

> [!WARNING]
> - **Do not run heavy computations on login nodes.** Use SLURM interactive or batch jobs.
> - **Do not store large data in your home directory**. It is small and your account might get locked.
> - **Do not share credentials** like private SSH keys and passwords.

---

# Accessing the cluster via terminal (SSH)

## Choose an SSH client

### Windows

- **Recommended**: [WSL](https://learn.microsoft.com/en-us/windows/wsl/) + `ssh`
- Alternative: [MobaXterm](https://mobaxterm.mobatek.net/)
- Avoid: Windows built-in OpenSSH (no built-in X-server) and PuTTY (clunky)

### macOS / Linux

Use terminal + `ssh`.

## Generate an SSH key pair

On your **local machine**:
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_tier1 -C "VSC - Tier-1"
```

When prompted for a passphrase: for security reasons, please set one.

Now, upload the public part `~/.ssh/id_rsa_tier1.pub` of the key pair to the [VSC account page](https://account.vscentrum.be/).

(Optional, but recommended) Add the key to your SSH agent so that you do not have to re-enter your passphrase each time you are using your key:

```bash
ssh-add ~/.ssh/id_rsa_tier1
```

## Set up an SSH config

Create or edit `~/.ssh/config` on your **local machine** (`~` stands for your home directory):

```sshconfig
Host tier1
  HostName tier1.hpc.ugent.be
  User <YOUR_USERNAME>
  ForwardAgent yes
```

Now connect:

```bash
ssh tier1
```

> [!IMPORTANT]
> **Checkpoint**: You can log in on the cluster.

## X-forwarding for GUI apps

When running GUI apps on the cluster, the graphical output needs to be "forwarded" over the SSH connection to the "X-server" running on your local machine. The X-server is responsible for displaying the graphical contents on your local machine. To enable X-forwarding, you need to connect with:

```bash
ssh -X tier1
```

> [!NOTE]
> macOS does not come with a built-in X-server. Also on Windows, you will have to install one except if you use WSL or MobaXterm. We recommend:
> - macOS: [XQuartz](https://www.xquartz.org/)
> - Windows: [VcXsrv](https://vcxsrv.com/)

---

# Accessing the cluster through OnDemand

## Log in to OnDemand

Open [OnDemand](https://tier1.hpc.ugent.be/) and authenticate.

## Use "Login Shell"

- Navigate to **Clusters** → **RHEL9 Login node Shell Access**.
- You should see a terminal in the browser.

Try:
```bash
hostname -f                    # print the full host name
whoami                         # print your user name
```

## Use "Desktop" (GUI session)

- Navigate to **Interactive Apps** → **Cluster Desktop**
- Here you can choose: *Cluster*, *Time*, *Account*, ... . Simply accept the defaults and press <kbd>Launch</kbd>.
- Wait till the session starts and click <kbd>Launch Cluster Desktop</kbd>.

> [!IMPORTANT]
> **Checkpoint**: You can open a file manager and a terminal inside the Desktop session.

---

# Brief Linux introduction (filesystem & basic commands)

## Where am I?

```bash
pwd                            # print path of current/working directory
```

## What’s here?

```bash
ls                             # list directory contents
ls -l                          # print in long format
ls -la                         # also show hidden files (those starting with a .)
```

## Move around

```bash
cd                             # change the working directory to your "home"
cd /usr/bin                    # change to /usr/bin
cd ..                          # go to parent directory
cd -                           # go to previous directory
```

## Make a working folder

```bash
mkdir -p $VSC_DATA/hpc-tutorial        # make a directory
cd $VSC_DATA/hpc-tutorial              # move into it
```

> [!NOTE]
> The weird notation you see here involving the `$` character means: substitute `$SOME_VAR` with the value stored in the variable named `SOME_VAR`. In this case `VSC_DATA` is a variable that contains a path to a personal storage location that you have access too. More on this later.

## Copy and move

```bash
cp /etc/hosts ./hosts.copy     # copy file /etc/hosts to hosts.copy inside your current directory (the dot . means your current directory)
mv hosts.copy hosts.moved      # move (in this case: rename) hosts.copy to hosts.moved
```

> [!IMPORTANT]
> **Checkpoint**: Run `ls -l` and confirm the file exists with the new name.

## Understand the cluster filesystem

Personal storage:
- `~`, `$HOME`, `$VSC_SCRATCH` (all equivalent): your home, small, fast, backed up, for configuration files
- `$VSC_HOME` your VSC home (remote file system), small, slow, backed up, for configuration files
- `$VSC_DATA`: bigger, still slow (remote file system), backed up, for data and software
- `$VSC_SCRATCH_PROJECTS_BASE/2022_200`: very big (though very full), fast, shared project space for data and software

> [!IMPORTANT]
> **Checkpoint**: Run `my_dodrio_quota` to discover the storage quota for your home and the project folder.

---

# File transfer to/from the cluster

## Transfer with `scp` (terminal)

From a terminal on your **local machine**:
- Copy a local file to the cluster:
  ```bash
  scp ./some_local_file.txt tier1:$VSC_DATA/hpc-tutorial/
  ```
- Copy a folder recursively:
  ```bash
  scp -r ./some_local_folder tier1:$VSC_DATA/hpc-tutorial/
  ```
- Copy a file from cluster to local:
  ```bash
  scp tier1:$VSC_DATA/hpc-tutorial/hosts.moved ./downloaded_hosts
  ```

> [!IMPORTANT]
> **Checkpoint**: Confirm with `ls` locally and on the cluster.

> [!TIP]
> For large transfers, `rsync` is more efficient.

## Transfer via OnDemand

In OnDemand:
- Open **Files → $VSC_DATA**.
- Upload/download using the UI inside `$VSC_DATA/hpc-tutorial`.

> [!IMPORTANT]
> **Checkpoint**: Upload a file and verify it appears in `$VSC_DATA/hpc-tutorial`.

---

# Editing files with vim (minimum survival vim)

Vim is a so-called "modal" editor. Depending on the mode it is in it will behave differently. The 2 most important ones of vim are: **insert mode** and **command mode**. This can feel very *awkward* at first to users familiar with "non-modal" editors like Microsoft Word or Notepad. Such editors only have one mode, namely *insert mode*.

Create and open a file:
```bash
cd $VSC_DATA/hpc-turorial
vim notes.txt
```

Vim will start in *command mode*. Inside vim:
- Press <kbd>i</kbd> to enter **insert mode**.
- Type a few lines (e.g., "Hello HPC").
- Press <kbd>Esc</kbd> to go back to **command mode**.
- Press <kbd>d</kbd> twice to delete an entire line.
- Press <kbd>u</kbd> to undo the last change.
- Type `:wq` and press <kbd>Enter</kbd> to *save and quit*

Other essential commands:
- `:q!`: quit without saving
- `:w`: save without quitting
- `/some_word`: search for `some_word`
- <kbd>n</kbd>: search for next match

> [!IMPORTANT]
> **Checkpoint**: Run `cat notes.txt` to print the contents of the file to the terminal.

---

# Introduction to modules (and a GUI example with `ncview`)

## Why modules?

On HPC, software is provided via "modules" so users can load specific versions of specific software without conflicts.

Common commands:

```bash
module avail ncview            # list modules available on this node that contain "ncview"
module spider ncview           # list modules available on any node that contain "ncview"
module load ncview             # load module "ncview"
module list                    # list loaded modules
module purge                   # unload all modules
```

> [!IMPORTANT]
> **Checkpoint**: `module list` shows `ncview` loaded.

## View a NetCDF file with `ncview`

### Option A: OnDemand Desktop

- Start an OnDemand Desktop session
- Open a terminal inside the Desktop
- Load `ncview`:
  ```bash
  module load ncview
  ```
- Run:
  ```bash
  ncview /data/leuven/314/vsc31497/software/src/HPC/support.wiki/extpar_2024.nc
  ```

### Option B: X-forwarding (terminal SSH)

If X-forwarding works on your machine, run this in a terminal:

```bash
ssh -X tier1
module load ncview
ncview /data/leuven/314/vsc31497/software/src/HPC/support.wiki/extpar_2024.nc
```

> [!IMPORTANT]
> **Checkpoint**: The `ncview` window opens and displays variables.

---

# Introduction to SLURM (interactive + batch)

## Login node vs. compute node

The cluster consists of login and compute nodes:
- Login nodes are for: lightweight commands
- Compute nodes are for: anything resource (CPU/memory/...) intensive

Access to compute nodes is through the job scheduling system SLURM.

## Useful SLURM commands

```bash
squeue                                  # your active jobs (in queue or running)
sacct -X --starttime=now-1weeks         # both active and finised jobs (since one week)
slurm_jobinfo <jobid>                   # information about a job
scancel <jobid>                         # cancel a job
```

## Credit accounts

- Credits are consumed by job run time.
- Check the balance of the accounts you can use on [Tier-1 project resources](https://resapp.hpc.ugent.be/):
- Specifying an **account** (using `-A <ACCOUNT>`) is obligatory when launching SLURM jobs.

> [!IMPORTANT]
> **Checkpoint**: Identify an account you can charge.

## Start an interactive job

Run:
```bash
srun -A <ACCOUNT> -p debug_milan_rhel9 -t 00:10:00 --pty bash -l
```

> [!NOTE]
> The compute nodes are distributed over several "partitions". A partition is a collection of nodes of a certain type (CPU/GPU/memory/...) and with a specific purpose (interactive/batch). Specifying the partition is done through `-p <PARTITION>`.

> [!TIP]
> Running jobs on the **debug_milan_rhel9** partition does not consume any credits.

Once the interactive session starts, you can run commands on the allocated compute node:
```bash
hostname -f
whoami
pwd
```

> [!IMPORTANT]
> **Checkpoint**: `hostname -f` should show a compute node name (not the login node).

Exit the interactive session:

```bash
exit
```

> [!TIP]
> To exit a session you can also use <kbd>Ctrl</kbd>+<kbd>D</kbd>.

## Submit a simple batch job script

Create a script:

```bash
cd $VSC_DATA/hpc-tutorial
vim hello.sbatch
```

Paste (adjust `<ACCOUNT>`):

```bash
#!/bin/bash -l
#SBATCH -J hello_hpc
#SBATCH -A <ACCOUNT>
#SBATCH -p cpu_milan_rhel9
#SBATCH -t 00:02:00
#SBATCH --cpus-per-task=1
#SBATCH -o hello_%j.out
#SBATCH -e hello_%j.err

echo "Job running on: $(hostname)"
echo "User: $(whoami)"
date
echo "Working dir: $(pwd)"
sleep 90
```

Submit:

```bash
sbatch hello.sbatch
```

Monitor:

```bash
squeue
```

When it finishes:

```bash
ls -l
cat hello_<JOBID>.out
```

> [!IMPORTANT]
> **Checkpoint**: Output file exists and contains a compute node hostname.

---

# Visual Studio Code + Remote SSH + GitHub Copilot

## Install VS Code + extensions (local machine)

Install:
- [Visual Studio Code](https://code.visualstudio.com/)
- Extension: **Remote - SSH**
- Extension: **GitHub Copilot** (and sign in -- you will need a GitHub account)

## Connect to the cluster using Remote SSH

- In VS Code: open **Command Palette** (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>) → **Remote-SSH: Connect to Host…**
- Choose `tier1` (from your `~/.ssh/config`) or add a new host.
- VS Code will open a new window connected to the cluster (login node).

> [!IMPORTANT]
> **Checkpoint**: The lower-left green indicator shows an SSH connection.

> [!NOTE]
> To get VS Code running on a compute node (e.g., when you'd like to work on a heavy Jupyter notebook) you have two options: either use the OnDemand VS Code app (easiest) or start a VS Code Tunnel on a compute node (e.g., through OnDemand) to which your local VS Code can then connect. This is out-of-scope of this tutorial though.

## Create a small project on the cluster

On the cluster (using the VS Code terminal), run:

```bash
mkdir -p $VSC_DATA/hpc-tutorial/project
cd $VSC_DATA/hpc-tutorial/project
git init
```

Create a file `compute.py` and let Copilot help you write a script that:
- parses an input number (e.g., through `--n <NUMBER>`)
- computes something small (e.g., the factorial)
- prints the output

Run:

```bash
python compute.py --help
python compute.py --n 5
```

> [!IMPORTANT]
> **Checkpoint**: The script runs and is able to print the factorial.

---

# Capstone mini-exercise

1. SSH into the cluster (`ssh tier1`)
2. Create `$VSC_DATA/hpc-tutorial/capstone`
3. Upload a text file (e.g. an empty `notes.txt`) using `scp` (or OnDemand Files)
4. Edit it with `vim`
5. Load a module (e.g., `ncview`) and observe `module list` output
6. Create and submit a SLURM job script (`hello.sbatch`) that writes CPU info (command: `lscpu`) to `results.txt`
7. Open the folder in VS Code and use Copilot to make a small improvement to the SLURM script (e.g., also write output from `module list` to `results.txt`)
