# Big Data Applications: Hadoop HDFS and MapReduce

This repository contains two Python programs demonstrated in the Jupyter/Google Colab notebook `m2.ipynb`. The programs illustrate basic Hadoop Distributed File System (HDFS) file operations and the MapReduce workflow using social-media hashtags.

## Project overview

### Program 1: University Assignment Storage using Hadoop HDFS

This program demonstrates how a university can organize assignment files by department using HDFS-style commands. It creates department directories, uploads sample assignment files, displays file contents and storage usage, moves files, and deletes files/directories.

**HDFS operations demonstrated**
- `-mkdir -p` — create directories
- `-put` — upload local files
- `-ls -R` — list directories and files recursively
- `-cat` — display file contents
- `-du` — display disk usage
- `-mv` — move or rename files
- `-rm` and `-rm -r` — delete files and directories

The notebook automatically selects its execution mode:
- **REAL HDFS** when the `hdfs` executable is available.
- **SIMULATED HDFS** when Hadoop is not installed. In this mode, operations are performed on a local folder named `hdfs_simulated`. This is a demonstration of HDFS-like operations, not a real Hadoop cluster.

### Program 2: Social Media Hashtag Analysis (Word Count MapReduce)

This program counts the frequency of hashtags in a set of sample social-media posts. It demonstrates the MapReduce stages:

1. **Map:** extract each hashtag and emit `(hashtag, 1)`.
2. **Combine:** locally add repeated hashtags to reduce intermediate data.
3. **Shuffle and sort:** group values by hashtag and sort the keys.
4. **Reduce:** add the values for each hashtag.
5. **Output:** display hashtag counts in descending frequency order.

Hashtags are converted to lowercase before counting, so tags such as `#Tech` and `#tech` are treated as the same hashtag. The notebook also includes `mapper` and `reducer` modes for Hadoop Streaming-style standard input/output.

## Technologies used

- Python 3
- Jupyter Notebook / Google Colab
- Hadoop HDFS commands (real HDFS if installed; otherwise local simulation)
- MapReduce concepts
- Python standard library: `os`, `shutil`, `subprocess`, `re`, `sys`, and `collections`

No third-party Python packages are required for the notebook as written.

## Repository contents

```text
.
├── README.md
└── m2.ipynb
```

The notebook creates its sample input files and output folders when the cells are executed. The generated files include `local_assignments/`, `hdfs_simulated/` (when running in simulation mode), and `posts.txt`.

## Requirements

- Python 3
- Jupyter Notebook or a Google Colab account
- For actual HDFS execution: a configured Hadoop installation with the `hdfs` command available and a running/accessible HDFS environment.
- Without Hadoop, Program 1 runs in its built-in local simulation mode.

## How to run

### Google Colab

1. Upload `m2.ipynb` to Google Colab or open it from your repository.
2. Run the notebook cells in order.
3. Review the output under each cell.

### Local Jupyter Notebook

1. Install Python 3 and Jupyter Notebook.
2. Open a terminal in the repository folder.
3. Start Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `m2.ipynb` and run all cells.

### Running Program 2 in Hadoop Streaming mode

The second program accepts command-line modes `mapper` and `reducer`; with no mode argument it runs the standalone demonstration. If the code is saved as `hashtag_analysis.py`, the modes can be run as:

```bash
python hashtag_analysis.py
python hashtag_analysis.py mapper < posts.txt
python hashtag_analysis.py reducer < mapped_and_sorted_output.txt
```

For the reducer to aggregate correctly, its input must be grouped/sorted by hashtag key, as Hadoop Streaming normally arranges reducer input. The notebook's standalone demo performs its own shuffle-and-sort stage.

## Inputs

### Program 1 input

Program 1 creates five local sample text files automatically; no manual input is required.

| Local input filename | Sample content | Department |
|---|---|---|
| `cse_dbms_assign1.txt` | `CSE - DBMS Assignment 1: ER Diagrams` | CSE |
| `cse_os_assign2.txt` | `CSE - Operating Systems Assignment 2: Scheduling` | CSE |
| `ece_dsp_assign1.txt` | `ECE - Digital Signal Processing Assignment 1` | ECE |
| `mech_thermo_assign1.txt` | `MECH - Thermodynamics Assignment 1` | MECH |
| `civil_struct_assign1.txt` | `CIVIL - Structural Analysis Assignment 1` | CIVIL |

The program creates the HDFS-style base path `/university/assignments`, department folders (`cse`, `ece`, `mech`, `civil`), and `/university/archive`.

### Program 2 input

Program 2 defines 12 sample social-media posts in the `SAMPLE_POSTS` variable and writes them to `posts.txt` automatically. Example lines:

```text
Loving the new phone camera! #tech #photography #Android
Weekend trip to Coorg was amazing #travel #nature #photography
Just finished my Hadoop assignment #BigData #Hadoop #college
```

The complete input is embedded in the notebook, so a separate dataset is not needed for the demonstration. To analyze other posts, replace the contents of `SAMPLE_POSTS` or provide text lines to the mapper.

## Outputs

### Program 1 output

When Hadoop is not installed, the notebook reports:

```text
Mode: SIMULATED HDFS (local folder)
```

The program then:
- Creates department and archive directories.
- Uploads the five sample assignment files.
- Displays the directory listing and selected file contents.
- Displays disk usage for department folders.
- Moves `cse_os_assign2.txt` to `/university/archive/`.
- Renames `mech_thermo_assign1.txt` to `mech_thermo_final.txt`.
- Deletes the archived `cse_os_assign2.txt`.
- Deletes the `/university/assignments/civil` directory.

At the end of the sample run, the remaining assignment files are:

```text
/university/assignments/cse/cse_dbms_assign1.txt
/university/assignments/ece/ece_dsp_assign1.txt
/university/assignments/mech/mech_thermo_final.txt
```

The final archive directory is empty, and the CIVIL assignment directory has been deleted. The notebook prints `Done.` when the program finishes.

**Note:** The exact directory listing metadata and file-size display are environment-dependent. In simulation mode, these are generated from local filesystem information.

### Program 2 output

The mapper/combiner demonstration reports:

```text
Mapper 1: 4 posts -> 12 pairs -> 11 after combiner
Mapper 2: 4 posts -> 12 pairs -> 11 after combiner
Mapper 3: 4 posts -> 11 pairs -> 9 after combiner
```

The hashtag frequency result from the notebook's built-in 12-post sample is:

| Hashtag | Count |
|---|---:|
| `#tech` | 5 |
| `#bigdata` | 3 |
| `#travel` | 3 |
| `#bengaluru` | 2 |
| `#coding` | 2 |
| `#cricket` | 2 |
| `#food` | 2 |
| `#foodie` | 2 |
| `#hadoop` | 2 |
| `#nature` | 2 |
| `#photography` | 2 |
| `#sports` | 2 |
| `#android` | 1 |
| `#biryani` | 1 |
| `#coffee` | 1 |
| `#college` | 1 |
| `#datascience` | 1 |
| `#ipl` | 1 |

**Most used hashtag:** `#tech` — 5 occurrences.

## Expected result

- Program 1 demonstrates the lifecycle of assignment files in an HDFS-style directory structure.
- Program 2 identifies popular hashtags by counting their occurrences using MapReduce stages.
- The standalone hashtag demo produces a ranked frequency table, with `#tech` as the most frequent tag for the included sample data.

## Limitations

- Program 1 uses a local filesystem simulation when Hadoop is unavailable; this does not demonstrate distributed storage, HDFS replication, or cluster behavior.
- Program 2 uses a small, hard-coded sample dataset. Results will change when the input posts are changed.
- The standalone MapReduce implementation illustrates the stages in Python; it does not launch a distributed Hadoop MapReduce job by itself.
