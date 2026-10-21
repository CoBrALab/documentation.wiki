# Goal

On Trillium, each user can have at most **500 jobs submitted** (pending + running) at once. To get model builds and DBM through the queue quickly, we want jobs that are:

- **small enough** to fit into backfill gaps (short, accurate walltimes), and
- **few enough** to stay under the 500-job limit.

This page shows you how to time your registrations, then choose a chunk size and walltimes that balance these two goals.

# Why this matters

Trillium gives every job a full node (192 cores) and charges our allocation for the whole node for as long as the job runs. Jobs also wait in the queue based on our group's fairshare. When our usage is high, a job can wait 12–30 hours for priority.

Backfill lets short jobs skip that wait: the scheduler slots them into gaps before larger jobs start. **This only works if your walltime is short and accurate.** A stage that runs for 2 minutes but asks for 4.5 hours will never fit a gap.

The pipeline's default walltimes are much longer than most of our jobs need, so always set them yourself (step 5).

# 1. Start an interactive debug session

```bash
debugjob
```

This gives you one node for one hour, without waiting in the normal queue. Use it for quick timing tests only. Real work should be submitted as batch jobs, which can run up to 24 h.

# 2. Set up your environment

```bash
module load cobralab
```

# 3. Time one registration

Pick one representative subject and identify:

- the **fixed image** (your starting target or template)
- the **moving image** (the subject scan)
- **masks**, if you use them

Then run one non-linear registration under `/usr/bin/time -v` (adjust the command to match your pipeline):

```bash
/usr/bin/time -v \
  antsRegistration_affine_SyN.sh \
  --skip-linear \
  --fixed-mask starting_target_mask.nii.gz \
  --moving-mask subject_mask.nii.gz \
  subject.nii.gz template.nii.gz \
  /tmp/prefix
```

From the `time -v` output, note three lines:

| Line | What it tells you |
|---|---|
| `Elapsed (wall clock) time` | How long one registration takes |
| `Percent of CPU this job got` | Divide by 100 to get roughly how many cores one registration uses |
| `Maximum resident set size` | Peak memory of one registration (in KB) |


You don't need to time the short stages (mask average, mask resample, shape update). They take seconds.

# 4. Choose a chunk size

`QBATCH_CHUNKSIZE` sets how many commands are packed into each job:

```bash
export QBATCH_CHUNKSIZE=<1-40>
```

- **Smaller chunks** -> shorter jobs -> better backfill, but more jobs.
- **Larger chunks** -> fewer jobs, but longer walltimes.

Approximate job counts at `QBATCH_CHUNKSIZE=1`:

| Script | Jobs |
|---|---|
| `modelbuild.sh` | ~ `subjects × 5 + 4` |
| `twolevel_modelbuild.sh` | ~ `(scans × 5 + 4) + (subjects × 5 + 4)` |

Pick the **smallest chunk size that keeps your total under 500**, counting any jobs you already have in the queue.

To check the real count before submitting, run the pipeline with `--dry-run`. It prints every command without submitting anything.

`modelbuild.sh` also has per-stage options (`--chunksize-short`, `--chunksize-linear`, `--chunksize-nonlinear`) if you want to pack the seconds-long short stages more heavily than the registrations.

# 5. Set walltimes for each stage type

Trillium's minimum walltime is **15 minutes**.

| Flag | Stages | Default | Recommended |
|---|---|---|---|
| `--walltime-short` | mask average, mask resample, shape update | 00:30:00 | `00:15:00` |
| `--walltime-linear` | rigid / similarity / affine registration | 0:45:00 | 1.5 × registration time × chunk size (min 00:15:00) |
| `--walltime-nonlinear` | nlin registration | 4:30:00 | 1.5 × registration time × chunk size (min 00:15:00) |

**Example:** one registration takes 4 minutes and you use `QBATCH_CHUNKSIZE=3`: 1.5 × 4 min × 3 = 18 min → `00:20:00`.

`twolevel_modelbuild.sh` passes these flags through to `modelbuild.sh`:

```bash
export QBATCH_CHUNKSIZE=3
twolevel_modelbuild.sh \
  --walltime-short 00:15:00 \
  --walltime-linear 00:20:00 \
  --walltime-nonlinear 00:20:00 \
  ... inputs.csv
```

# 6. Check and adjust after the first iteration

Once the first round of stages has run, compare the real run times with your limits:

```bash
sacct -u $USER -S today -X --format=jobname%60,elapsed,timelimit,state
```

If your jobs finish far below their limits, lower the walltimes for your next run.


# Quick checklist

- [ ] Timed one registration with `/usr/bin/time -v`
- [ ] Chose a chunk size that keeps total jobs under 500 (checked with `--dry-run`)
- [ ] Set `--walltime-short 00:15:00`
- [ ] Set `--walltime-linear` and `--walltime-nonlinear` from your timing (min 15 min)
- [ ] Checked real run times after the first iteration and adjusted




# How to pack jobs

A Trillium node has 192 cores, and a single registration rarely uses them all. Instead of one registration per job, run several at once in each job. Each job still finishes quickly enough for backfill, but you submit far fewer jobs and get much more done per node.

## Step 1: Read four numbers from your timing test

From the `/usr/bin/time -v` output of one registration (see "Time one registration" above):

| Symbol | `time -v` line | What it means |
|---|---|---|
| **T** | `Elapsed (wall clock) time` | Wall time for one registration, in seconds |
| **C** | `Percent of CPU this job got` ÷ 100 | Cores one registration actually uses |
| **W** | `User time` + `System time` | Total work in one registration, in core-seconds |
| **M** | `Maximum resident set size` ÷ 1,000,000 | Peak memory, in GB |

## Step 2: Choose how many registrations per job (N)

For each candidate N (use values that divide 192 evenly: 2, 3, 4, 6, 8, 12, 16, 24…):

- **Threads per registration** = 192 ÷ N
- **Estimated job time** ≈ the larger of T and (W × N ÷ 192)
- **Walltime** = 1.5 × estimated job time, rounded up, and at least 15 minutes (Trillium's minimum)
- **Memory check:** N × M must stay under ~650 GB

**Pick the largest N whose walltime is still 15 minutes**, or whatever short limit you're aiming for. That keeps jobs backfill-friendly while cutting the job count as much as possible.

## Step 3: Set qbatch variables

```bash
export QBATCH_CHUNKSIZE=<N>   # registrations per job
export QBATCH_CORES=<N>       # run them all at once
```

qbatch gives each registration 192 ÷ N threads automatically, and `antsRegistration_affine_SyN.sh` picks that up, so you don't need to set threads yourself.

Then pass the walltime to the pipeline, e.g. `--walltime-nonlinear 00:15:00`.

## Step 4: Verify in a debug session

Before a full run, check that N registrations at once behave as expected:

```bash
debugjob
module load cobralab
export THREADS_PER_COMMAND=<192/N>   # what qbatch would set in a real job
# commands.txt: N registration commands, different subjects, separate output folders
/usr/bin/time -v parallel -j <N> < commands.txt
```

Success looks like:
- `Elapsed` close to your estimated job time
- `Percent of CPU` well above your single-registration value, ideally 15,000–19,000% (the node is mostly busy)

## Worked example: with numbers!

One nonlinear registration (`antsRegistration_affine_SyN.sh --skip-linear`) 

| | Value |
|---|---|
| T (wall time) | 213 s (3:33) |
| C (cores used) | 5856% ÷ 100 ≈ **59 cores** |
| W (total work) | 12,375 + 114 ≈ **12,500 core-seconds** |
| M (peak memory) | 6.3 GB |

On its own, this registration uses about 59 of 192 cores, so roughly 70% of the node sits idle.

| N per job | Threads each | Est. job time (larger of T and W×N÷192) | Walltime (1.5×, min 15 min) | Memory (N×M) |
|---|---|---|---|---|
| 1 | 192 | 213 s (3.6 min) | 00:15:00 | 6 GB |
| 4 | 48 | 260 s (4.3 min) | 00:15:00 | 25 GB |
| 6 | 32 | 390 s (6.5 min) | 00:15:00 | 38 GB |
| **8** | **24** | **520 s (8.7 min)** | **00:15:00** | **51 GB** |
| 12 | 16 | 780 s (13 min) | 00:20:00 | 76 GB |

**N = 8 is the largest value that still fits a 15-minute walltime**, and memory is nowhere near the limit. Settings:

```bash
export QBATCH_CHUNKSIZE=8
export QBATCH_CORES=8
twolevel_modelbuild.sh \
  --walltime-short 00:15:00 \
  --walltime-linear 00:15:00 \
  --walltime-nonlinear 00:15:00 \
  ... inputs.csv
```

For 235 nonlinear registrations, that's about **30 jobs instead of 235**, each finishing in under 10 minutes.

Confirm with the debug test in Step 4, then check a few real jobs with `seff <jobid>` after the first iteration.