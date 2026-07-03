# NetLogo HPC Job Generator - User Documentation

## Overview

The NetLogo HPC Job Generator is a graphical desktop application built with Python and Tkinter that helps you create SLURM batch scripts and modified NetLogo headless scripts for running NetLogo experiments on High-Performance Computing (HPC) clusters. The application automates the complex configuration needed to run NetLogo efficiently on SLURM-based HPC systems.

## Table of Contents

1. [Installation](#installation)
2. [Getting Started](#getting-started)
3. [User Interface Guide](#user-interface-guide)
4. [Configuration Fields](#configuration-fields)
5. [Generating Scripts](#generating-scripts)
6. [Understanding the Output](#understanding-the-output)
7. [Best Practices](#best-practices)
8. [Troubleshooting](#troubleshooting)
9. [FAQ](#faq)

---

## Installation

### Prerequisites
- Python 3.x installed on your system
- Tkinter (usually comes with Python on Linux/Mac, may need separate installation on Windows)

### Installation Steps

1. **Save the application script**
   Save the Python script as `netlogo_hpc_gui.py` on your local machine or HPC login node.

2. **Make it executable (Linux/Mac)**
   ```bash
   chmod +x netlogo_hpc_gui.py
   ```

3. **Run the application**
   ```bash
   python3 netlogo_hpc_gui.py
   ```
   or
   ```bash
   ./netlogo_hpc_gui.py
   ```

---

## Getting Started

### Quick Start Workflow

1. **Prepare your NetLogo files**
   - Ensure your NetLogo model (.nlogo) is ready
   - Create an XML experiment file (or have one ready)
   - Know the path to your NetLogo installation on the HPC

2. **Launch the application**
   Start the GUI as described above.

3. **Fill in the configuration**
   - Browse to select your model file
   - Browse to select your XML setup file
   - Specify your NetLogo installation directory
   - Configure SLURM and resource settings

4. **Generate scripts**
   - Click "Update Calculations" to see recommended resource allocation
   - Generate the SLURM script and/or modified headless script
   - Save the generated scripts to your working directory

5. **Submit to HPC**
   ```bash
   sbatch your_generated_slurm_script.sh
   ```

---

## User Interface Guide

### Main Window Layout

The application window is divided into several logical sections:

#### 1. **File Selection Section**
- **Model File (.nlogo)**: Your NetLogo model file
- **XML Setup File**: The experiment configuration XML
- **NetLogo Installation Directory**: Where NetLogo is installed on the HPC

#### 2. **SLURM Configuration Section**
- **Account**: Your HPC project account
- **Partition**: The SLURM partition to use
- **QOS**: Quality of Service setting
- **Experiment Name**: Name for your job (used for filenames)

#### 3. **Resource Configuration Section**
- **Time Limit**: Hours for the job
- **Total Memory**: Available memory on the node (GB)
- **Memory per Run**: Memory required per parallel run (GB)
- **Total Cores**: Available cores on the node
- **GC Threads**: Garbage collection threads to reserve

#### 4. **Calculated Resources Section**
- Automatically updates to show:
  - Parallel Runs (P): Number of experiments running simultaneously
  - Total Memory Needed: Combined memory requirement

#### 5. **Action Buttons**
- **Update Calculations**: Recalculate resource allocation
- **Generate SLURM Script**: Create only the SLURM batch script
- **Modify NetLogo Headless**: Create only the headless script
- **Generate Both**: Create both scripts in one view

---

## Configuration Fields

### File Selection Fields

| Field | Description | Example |
|-------|-------------|---------|
| Model File | Path to your .nlogo model file | `/home/user/models/wolf.nlogo` |
| XML Setup File | Path to your experiment XML file | `/home/user/models/experiment.xml` |
| NetLogo Installation | Directory containing NetLogo | `/work/user/NetLogo-6.4.0-64` |

### SLURM Configuration Fields

| Field | Description | Example |
|-------|-------------|---------|
| Account | Your HPC project account | `e723-gpolhill` |
| Partition | SLURM partition name | `standard` |
| QOS | Quality of Service level | `lowpriority` |
| Experiment Name | Job identifier | `wolf-experiment` |

### Resource Configuration Fields

| Field | Description | Example |
|-------|-------------|---------|
| Time Limit | Maximum job runtime (hours) | `1` (1 hour) |
| Total Memory | Total RAM on node (GB) | `128` |
| Memory per Run | RAM per parallel run (GB) | `1` |
| Total Cores | CPU cores available | `128` |
| GC Threads | Threads for garbage collection | `2` |

---

## Generating Scripts

### 1. Generate SLURM Script

This creates a batch script for SLURM submission. The script includes:

- **#SBATCH directives** for resource allocation
- **srun command** to execute the parallel runs
- **Environment variables** for job identification

**When to use**: You have a working netlogo-headless.sh and just need the SLURM submission script.

### 2. Modify NetLogo Headless Script

This creates a customized version of `netlogo-headless.sh` with:

- **Java preferences directory** handling (avoids userPrefs errors)
- **Memory allocation** (-Xmx) based on your settings
- **Garbage collection tuning** (ParallelGC with configurable threads)
- **Home directory** set to your working directory

**When to use**: You need to customize the JVM parameters or fix issues with the default headless script.

### 3. Generate Both

Creates a combined view with both scripts for review and saving separately.

---

## Understanding the Output

### SLURM Script Output

The generated SLURM script contains:

```bash
#!/bin/sh
#SBATCH --time=01:00:00           # Maximum runtime
#SBATCH --partition=standard      # Queue/partition
#SBATCH --qos=lowpriority         # Quality of Service
#SBATCH --job-name=experiment     # Job name
#SBATCH --nodes=1                 # Single node (recommended)
#SBATCH --ntasks-per-node=16      # Parallel runs
#SBATCH --mem=16G                 # Total memory requested
#SBATCH --account=your-account    # Project account
#SBATCH --mincpus=18              # Cores needed (runs + GC)
```

### Headless Script Output

The modified headless script includes:

```bash
JVM_OPTS=(
  -Djava.util.prefs.userRoot=$prefs    # Preferences directory
  -Duser.home=$PWD                      # Working directory
  -Xmx1024M                            # Memory allocation
  -XX:+UseParallelGC                   # GC selection
  -XX:ParallelGCThreads=2              # GC threads
  -Dfile.encoding=UTF-8                # Character encoding
  # ... additional Java options
)
```

### Output Files

When the job runs, it creates:

- **CSV file**: `{job-name}-{node}-{job-id}.csv` - Results table
- **Text file**: `{job-name}-{node}-{job-id}.txt` - Console output (error messages)
- Output and error are sent to `/dev/null` (can be modified in the script)

---

## Best Practices

### 1. **Model Preparation**
- **Remove interactive commands**: Ensure your model has no `inspect`, `watch`, `user-*`, or `hubnet` commands
- **Wrap code carefully**: Use `carefully [ setup ] [ tick print (word "ERROR! " error-message) stop ]` instead of plain `setup`
- **Set time-limit**: Ensure time-limit is not 0; use a large number like `1000000`
- **Unique output**: Ensure each run writes to unique files to avoid overwriting

### 2. **Resource Planning**
- **Memory calculation**: Estimate memory per run conservatively
- **Core allocation**: Reserve some cores for system overhead
- **Time estimation**: Start with shorter time limits and adjust

### 3. **File Organization**
- Keep all files in the same directory
- Use clear naming conventions for experiments
- Save generated scripts in your working directory

### 4. **Testing**
- Test with a small number of runs first
- Use the `--table` output to verify results
- Check error logs for issues

---

## Troubleshooting

### Common Issues and Solutions

#### Issue: "JAVA_HOME undefined" warning
**Solution**: Set JAVA_HOME in your environment or add it to the headless script.

#### Issue: "userPrefs" error messages
**Solution**: The generated headless script handles this with `-Djava.util.prefs.userRoot`

#### Issue: Job fails with out-of-memory
**Solution**: Increase "Memory per Run" and update calculations.

#### Issue: Output files are overwritten
**Solution**: Ensure your model uses unique filenames per run or use the `--table` output only.

#### Issue: SLURM rejects the script
**Solution**: Check partition, QOS, and account values match your HPC environment.

#### Issue: Runs not starting in parallel
**Solution**: Verify `--ntasks-per-node` matches the calculated P value.

---

## FAQ

**Q: Do I need to modify my NetLogo model?**
A: Yes, you should wrap `setup` and `go` in `carefully` blocks and remove interactive commands.

**Q: What's the difference between --threads and parallel runs?**
A: `--threads` refers to NetLogo internal threads (use 1 for stability). Parallel runs means multiple separate NetLogo processes running simultaneously.

**Q: Can I use this with non-SLURM systems?**
A: The application is designed for SLURM. Other schedulers (PBS, SGE) would need modifications.

**Q: Why do we set output to /dev/null?**
A: To reduce disk I/O. You can change this in the generated script if you need logs.

**Q: How do I know the right memory per run?**
A: Start with a conservative estimate (1-2GB) and increase if your model needs more.

**Q: Can I run different experiments with this tool?**
A: Yes, just select different model/XML files and use a different experiment name.

**Q: What if my NetLogo version is different from 6.4.0?**
A: The headless script references version 6.4.0. You may need to adjust the JAR path in the generated script.

**Q: How do I view error messages?**
A: Change the `--error` directive in the SLURM script from `/dev/null` to a filename with `%x-%n-%j.err`.

---

## Support

For additional support:
1. Check the NetLogo documentation: https://ccl.northwestern.edu/netlogo/docs/
2. Review SLURM documentation: https://slurm.schedmd.com/documentation.html
3. Consult your HPC center's user guide for specific environment settings

---

## Quick Reference Card

### Minimum Required Fields
- [ ] Model File (.nlogo)
- [ ] XML Setup File
- [ ] NetLogo Installation Directory
- [ ] Experiment Name
- [ ] Account name
- [ ] Partition name
- [ ] QOS setting
- [ ] Memory per Run

### Check Before Submission
- [ ] Model has no interactive commands
- [ ] Setup/Go wrapped in carefully blocks
- [ ] Time-limit not 0
- [ ] Unique output filenames
- [ ] Resource calculations updated
- [ ] Scripts saved to working directory
- [ ] PATH to headless script is correct

### Common Commands
```bash
# Submit job
sbatch my_experiment.sh

# Check job status
squeue -u $USER

# Cancel job
scancel JOB_ID

# Check output
cat experiment-name*.txt
cat experiment-name*.csv
```# NetLogoSlurmTk
a slurm creation script
