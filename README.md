[README-2.md](https://github.com/user-attachments/files/35853101/README-2.md)# Big Data Laboratory Projects — Modules M2 to M5

This repository contains the practical programs from four notebook modules. Each module is documented separately below, including its purpose, input data, processing steps, and outputs recorded in the uploaded notebooks.

> **Notebook files:** `m2(1).ipynb`, `connect_M3_MongoDB_Programs_.ipynb`, `M4.ipynb`, and `M5.ipynb`.
>
> The examples and results below are based on the uploaded notebooks. Some notebooks generate sample data inside the code instead of reading a separate dataset file.

---

## Table of Contents

- [Module 2 — Hadoop HDFS and MapReduce](#module-2--hadoop-hdfs-and-mapreduce)
- [Module 3 — MongoDB Programs](#module-3--mongodb-programs)
- [Module 4 — Apache Spark SQL and Data Engineering](#module-4--apache-spark-sql-and-data-engineering)
- [Module 5 — Apache Spark Analytics and Streaming](#module-5--apache-spark-analytics-and-streaming)
- [Requirements and Execution](#requirements-and-execution)
- [Suggested GitHub Repository Structure](#suggested-github-repository-structure)
- [Important Notes](#important-notes)

---

# Module 2 — Hadoop HDFS and MapReduce

**Notebook:** `m2(1).ipynb`

This module contains two programs.

## Program 1: University Assignment Storage using Hadoop HDFS

### Objective
Demonstrate HDFS-style file management for university assignment documents organized by department.

### Technologies
- Python 3
- Hadoop HDFS command-line interface (when installed)
- Python filesystem modules for the notebook's local simulation mode

### Input

The program creates these five text files automatically:

| File | Content |
|---|---|
| `cse_dbms_assign1.txt` | `CSE - DBMS Assignment 1: ER Diagrams` |
| `cse_os_assign2.txt` | `CSE - Operating Systems Assignment 2: Scheduling` |
| `ece_dsp_assign1.txt` | `ECE - Digital Signal Processing Assignment 1` |
| `mech_thermo_assign1.txt` | `MECH - Thermodynamics Assignment 1` |
| `civil_struct_assign1.txt` | `CIVIL - Structural Analysis Assignment 1` |

### Operations performed
1. Create department directories for CSE, ECE, MECH, and CIVIL.
2. Create an archive directory.
3. Upload assignment files.
4. List directories and files.
5. Display selected file contents and disk usage.
6. Move the CSE Operating Systems assignment to the archive.
7. Rename the MECH assignment to `mech_thermo_final.txt`.
8. Delete the archived CSE file and the CIVIL directory.

### Output recorded in the notebook
The notebook ran in **SIMULATED HDFS (local folder)** mode. It created the local simulation structure and completed the operations.

Final remaining files shown by the notebook:

```text
/university/assignments/cse/cse_dbms_assign1.txt
/university/assignments/ece/ece_dsp_assign1.txt
/university/assignments/mech/mech_thermo_final.txt
```

The archive directory is empty and the CIVIL assignment directory has been removed. The notebook ends with:

```text
Done.
```

## Program 2: Social Media Hashtag Analysis using MapReduce

### Objective
Count hashtag occurrences in social-media posts using Map, Combine, Shuffle/Sort, and Reduce stages.

### Technologies
- Python 3
- Regular expressions
- Python `collections`
- Hadoop Streaming-compatible mapper and reducer modes

### Input
The notebook defines 12 sample posts in `SAMPLE_POSTS` and writes them to `posts.txt`. Example:

```text
Loving the new phone camera! #tech #photography #Android
Weekend trip to Coorg was amazing #travel #nature #photography
Just finished my Hadoop assignment #BigData #Hadoop #college
```

### Processing
- **Map:** extract hashtags and emit `(hashtag, 1)`.
- **Combine:** add repeated hashtags locally for each mapper.
- **Shuffle and Sort:** group values by hashtag.
- **Reduce:** calculate the total count for each hashtag.
- Hashtags are converted to lowercase before counting.

### Output recorded in the notebook

```text
Mapper 1: 4 posts -> 12 pairs -> 11 after combiner
Mapper 2: 4 posts -> 12 pairs -> 11 after combiner
Mapper 3: 4 posts -> 11 pairs -> 9 after combiner

=== HASHTAG FREQUENCY ===
Hashtag         Count
--------------------------------
#tech           5
#bigdata        3
#travel         3
#bengaluru      2
#coding         2
#cricket        2
#food           2
#foodie         2
#hadoop         2
#nature         2
#photography    2
#sports         2
#android        1
#biryani        1
#coffee         1
#college        1
#datascience    1
#ipl            1

Most used hashtag: #tech (5 times)
```

---

# Module 3 — MongoDB Programs

**Notebook:** `connect_M3_MongoDB_Programs_.ipynb`

This module contains five MongoDB programs using Python and PyMongo. The notebook connects to MongoDB Atlas and uses separate databases and collections for the examples.

### Technologies
- Python 3
- MongoDB Atlas
- PyMongo
- `dnspython`
- `certifi`

Install the Python dependencies:

```bash
pip install pymongo dnspython certifi
```

## Program 1: Library Management System

### Input
Three book documents are inserted into `LibraryDB`, collection `Books`.

```json
[
  {
    "book_id": 1,
    "title": "Wings of Fire",
    "author": "A.P.J. Abdul Kalam",
    "price": 250
  },
  {
    "book_id": 2,
    "title": "The Alchemist",
    "author": "Paulo Coelho",
    "price": 300
  },
  {
    "book_id": 3,
    "title": "India After Gandhi",
    "author": "Ramachandra Guha",
    "price": 450
  }
]
```

### Operations and output
- Insert and display all three books.
- Update the author of book 1 to `Dr. A.P.J. Abdul Kalam`.
- Delete book 2.

The final records shown are:

```text
{'book_id': 1, 'title': 'Wings of Fire',
 'author': 'Dr. A.P.J. Abdul Kalam', 'price': 250}

{'book_id': 3, 'title': 'India After Gandhi',
 'author': 'Ramachandra Guha', 'price': 450}
```

## Program 2: Student Performance Analysis

### Input
Five student documents are inserted into `CollegeDB`, collection `Student`.

```json
[
  {"name": "Arjun", "marks": 95},
  {"name": "Ananya", "marks": 92},
  {"name": "Priya", "marks": 88},
  {"name": "Rahul", "marks": 75},
  {"name": "Sneha", "marks": 68}
]
```

### Operations and output
- Display all student records.
- Find students scoring more than 80 marks.
- Count students scoring above 80.

```text
Students scoring more than 80:
Arjun   95
Ananya  92
Priya   88

Number of students scoring above 80: 3
```

## Program 3: Dynamic E-Commerce Product Catalog

### Input
Four product documents are inserted into `ECommerceDB`, collection `Products`.

```json
[
  {"product_id": 101, "name": "Laptop", "category": "Electronics", "price": 55000, "stock": 10},
  {"product_id": 102, "name": "Smartphone", "category": "Electronics", "price": 25000, "stock": 20},
  {"product_id": 103, "name": "Headphones", "category": "Accessories", "price": 2000, "stock": 50},
  {"product_id": 104, "name": "Keyboard", "category": "Accessories", "price": 1500, "stock": 30}
]
```

### Operations and output
- Display all products.
- Find products priced below 30,000.
- Change the Laptop price from 55,000 to 52,000.
- Increase Smartphone stock by 5.
- Count all products.

```text
Laptop updated:
price = 52000

Smartphone updated:
stock = 25

Total products: 4
```

## Program 4: IoT Telemetry and Analytics

### Input
The program creates two sensor buckets in `IoTDB`, collection `SensorBuckets`. Each sensor has three readings containing timestamp, temperature, vibration, and voltage.

Example readings:

```json
{
  "sensor_id": "SENSOR_01",
  "readings": [
    {"temperature": 28.5, "vibration": 1.2, "voltage": 3.3},
    {"temperature": 29.0, "vibration": 1.4, "voltage": 3.2},
    {"temperature": 30.0, "vibration": 1.3, "voltage": 3.3}
  ]
}
```

A second bucket is created for `SENSOR_02`, with three readings.

### Operations and output
- Store readings in time-based buckets.
- Create a compound index on `sensor_id` and `bucket_start`.
- Calculate average temperature, vibration, and voltage for each sensor.
- Count stored buckets.

```text
SENSOR_01
Average temperature: 29.1667
Average vibration:   1.3000
Average voltage:     3.2667
Total readings:      3

SENSOR_02
Average temperature: 31.1667
Average vibration:   2.1333
Average voltage:     3.1333
Total readings:      3

Total buckets: 2
```

The timestamps are generated dynamically when the notebook runs.

## Program 5: Multi-Document ACID Transactions

### Input
The program uses `AssetManagementDB` with `Assets` and `TransactionLogs` collections.

Sample asset:

```json
{
  "asset_id": "ASSET_DEMO_001",
  "name": "Laptop",
  "status": "Available",
  "assigned_to": null
}
```

The transaction attempts to assign the asset to `Student_101` and insert an audit log in the same transaction.

### Output recorded in the notebook

```text
1. Asset record is ready.
Transaction failed: Asset is not available for assignment.
Check the error before retrying.

Current asset record:
{
  'asset_id': 'ASSET_DEMO_001',
  'assigned_to': 'Student_101',
  'name': 'Laptop',
  'status': 'Assigned'
}

Transaction log:
{
  'log_id': 'LOG_DEMO_001',
  'asset_id': 'ASSET_DEMO_001',
  'action': 'ASSIGNED',
  'assigned_to': 'Student_101'
}
```

The notebook's recorded run shows the transaction failure message and the final asset/log records above. Transaction behavior can depend on the existing MongoDB data and Atlas deployment configuration.

---

# Module 4 — Apache Spark SQL and Data Engineering

**Notebook:** `M4.ipynb`

This module contains four practical projects using PySpark and Spark SQL.

### Technologies
- Python 3
- Apache Spark / PySpark
- Spark SQL
- Parquet and ORC storage formats

Install PySpark:

```bash
pip install pyspark
```

## Program 1: Employee Database and Salary Analysis

### Input
Six employee records are inserted into the `company_db` database and `Employee` table.

| emp_id | emp_name | department | salary |
|---:|---|---|---:|
| 1 | Arjun | IT | 60000 |
| 2 | Priya | HR | 45000 |
| 3 | Rahul | Finance | 75000 |
| 4 | Sneha | IT | 55000 |
| 5 | Kiran | Marketing | 40000 |
| 6 | Varsha | IT | 65000 |

### Operations and output
- Create the employee table using Parquet.
- Insert and display employee records.
- Filter employees earning more than ₹50,000.
- Count the filtered records.

```text
Employees earning more than Rs. 50,000:
Sneha   IT       55000
Varsha  IT       65000
Arjun   IT       60000
Rahul   Finance  75000

Total Employees Above 50000: 4
```

## Program 2: Sales Data Processing

### Input
Eight sales records are created in a Spark DataFrame.

| sale_id | product | sales |
|---:|---|---:|
| 101 | Laptop | 55000 |
| 102 | Mouse | 500 |
| 103 | Keyboard | 1500 |
| 104 | Mobile | 25000 |
| 105 | Monitor | 12000 |
| 106 | Headphones | 3000 |
| 107 | Printer | 18000 |
| 108 | Tablet | 9500 |

### Operations and output
- Create and display the sales DataFrame.
- Filter sales greater than ₹10,000.
- Store the filtered data.
- Read the stored data and verify the record count.

```text
Filtered sales:
Laptop   55000
Mobile   25000
Monitor  12000
Printer  18000

Total Filtered Records: 4
```

## Project 3: Financial Clickstream ETL Pipeline

### Input
Seven raw log entries are created in the notebook. They include HTTP requests, status codes, client IP addresses, user agents, and one invalid log record.

Example:

```text
192.168.1.10 - - [02/Nov/2026:10:15:30 +0530] "GET /login HTTP/1.1" 200 1200 "Mozilla/5.0"
192.168.1.11 - - [02/Nov/2026:10:16:30 +0530] "POST /transfer HTTP/1.1" 200 1500 "Chrome/120.0"
10.0.0.5 - - [02/Nov/2026:10:17:30 +0530] "GET /account HTTP/1.1" 404 500 "Mozilla/5.0"
INVALID LOG RECORD
```

### Processing
1. Parse IP address, timestamp, HTTP method, URL, status code, and user agent.
2. Remove incomplete or malformed records.
3. Keep successful HTTP responses (status codes 200–299).
4. Remove bot and crawler traffic.
5. Mask client IP addresses.
6. Store the sanitized dataset in Parquet format.
7. Read the stored dataset for verification.

### Output
The notebook displays the parsed, valid, successful, and human-user records, then confirms:

```text
Log Parsing Completed!
Valid Log Records:
Successful Requests:
Human User Requests:
IP Addresses Masked Successfully!
Clickstream Data Stored Successfully!
Final Sanitized Clickstream Dataset:
```

The saved output shows masked IP values in the form `192.168.xxx.xxx`. The invalid record, unsuccessful response, and bot/crawler request are excluded by the corresponding filtering stages.

## Project 4: Enterprise Retail Data Warehouse

### Input
Eight retail transactions are created with transaction ID, customer ID, product category, region, nested item details, year, and month.

Example:

```text
(101, 1001, "Electronics", "South",
 [(1, 2, 25000.0), (2, 1, 15000.0)], 2026, 1)

(102, 1002, "Clothing", "North",
 [(3, 3, 2000.0)], 2026, 1)
```

The complete dataset has eight records covering January to April 2026 and the South, North, West, and East regions.

### Processing
- Create a retail staging table.
- Create an ORC table.
- Create a partitioned ORC table by transaction year and month.
- Create a bucketed ORC table using product category.
- Analyze product-category revenue.
- Calculate monthly revenue and rolling three-month revenue.
- Analyze regional revenue performance.

### Output recorded in the notebook

**Top performing product categories**

| Category | Total revenue |
|---|---:|
| Electronics | 170000.0 |
| Furniture | 44000.0 |
| Clothing | 24500.0 |

**Monthly revenue**

| Year | Month | Revenue | Rolling 3-month revenue |
|---:|---:|---:|---:|
| 2026 | 1 | 71000.0 | 71000.0 |
| 2026 | 2 | 69000.0 | 140000.0 |
| 2026 | 3 | 66000.0 | 206000.0 |
| 2026 | 4 | 32500.0 | 167500.0 |

**Regional revenue**

| Region | Total revenue | Regional velocity index |
|---|---:|---:|
| South | 101500.0 | 1.70 |
| North | 66000.0 | 1.11 |
| West | 65000.0 | 1.09 |
| East | 6000.0 | 0.10 |

**Final verification**

```text
Total Transactions: 8
Partitioned Records: 8
Bucketed Records: 8
Provider: ORC
PROJECT COMPLETED
```

Partitions displayed by the notebook:

```text
transaction_year=2026/transaction_month=1
transaction_year=2026/transaction_month=2
transaction_year=2026/transaction_month=3
transaction_year=2026/transaction_month=4
```

---

# Module 5 — Apache Spark Analytics and Streaming

**Notebook:** `M5.ipynb`

This module contains three case studies using PySpark.

### Technologies
- Python 3
- Apache Spark / PySpark
- Spark SQL and DataFrames
- Spark Structured Streaming
- Spark ML feature transformers (`Tokenizer`, `HashingTF`, `IDF`)

Install PySpark:

```bash
pip install pyspark
```

## Case Study 1: Movie Review Sentiment Analysis and Website Visit Analytics

### Part A — Movie review sentiment analysis

#### Input
Ten movie review records are created in the notebook.

| Review ID | Movie | Review | Sentiment |
|---:|---|---|---|
| 1 | Avengers | Excellent movie | Positive |
| 2 | Titanic | Very emotional | Positive |
| 3 | Joker | Worst movie | Negative |
| 4 | Inception | Amazing story | Positive |
| 5 | Batman | Not interesting | Negative |
| 6 | Avatar | Beautiful visuals | Positive |
| 7 | Frozen | Boring movie | Negative |
| 8 | Interstellar | Outstanding movie | Positive |
| 9 | Cars | Not good | Negative |
| 10 | Coco | Wonderful movie | Positive |

#### Output

```text
Sentiment   Total_Reviews
Positive    6
Negative    4

Positive Reviews: 6
Negative Reviews: 4
```

### Part B — Website visit analytics

#### Input
Twenty website visit records are created with `Visit_ID` and `Page_URL`. The visited pages include `/home`, `/about`, `/products`, `/contact`, `/services`, and `/blog`.

#### Output

Page visit counts recorded:

| Page URL | Visits |
|---|---:|
| `/home` | 7 |
| `/products` | 6 |
| `/about` | 2 |
| `/services` | 2 |
| `/contact` | 2 |
| `/blog` | 1 |

The top five most visited pages are displayed in descending order of visit count.

## Case Study 2: Real-Time Fraud Detection using Spark Structured Streaming

### Input
The streaming program expects CSV transaction files with this schema:

| Column | Data type |
|---|---|
| transaction_id | Integer |
| card_id | String |
| amount | Double |
| city | String |
| timestamp | Timestamp |

The notebook creates these five sample transactions:

```text
transaction_id,card_id,amount,city,timestamp
101,CARD001,5000,Davangere,2026-11-02 10:00:00
102,CARD002,75000,Bengaluru,2026-11-02 10:01:00
103,CARD003,12000,Mysuru,2026-11-02 10:02:00
104,CARD004,95000,Mumbai,2026-11-02 10:03:00
105,CARD005,3000,Hubballi,2026-11-02 10:04:00
```

### Processing
- Read incoming CSV files with Spark Structured Streaming.
- Process up to one new file per trigger.
- Apply the fraud rule `amount > 50000`.
- Write matching records to the console in append mode.

### Output
The notebook records these setup messages:

```text
Fraud Detection Spark Session Started!
Streaming Data Source Connected!
Fraud Detection Rule Applied!
Real-Time Fraud Detection Started!
Sample Transactions Uploaded!
Streaming Process Stopped!
```

The rule selects the sample transactions with IDs **102** and **104** (amounts 75,000 and 95,000). The uploaded notebook does not contain a captured console table of the streaming query results.

> The notebook initially prints `CSV file not found!` for `/content/transactions.csv`. It later writes a sample file under `input_path + "/transactions1.csv"`. Ensure the streaming input directory exists and the path is configured as a directory before running this case study in a fresh environment.

## Case Study 3: Intelligent Search Engine and PageRank using Spark

### Input

**Documents**

```text
1: Spark Big Data Processing Framework
2: Python Programming and Machine Learning
3: Big Data Analytics using Spark
4: Machine Learning and Artificial Intelligence
5: Spark Data Processing and Analytics
```

**Link relationships**

```text
(1, 2)
(1, 3)
(2, 3)
(2, 4)
(3, 1)
(3, 5)
(4, 5)
(5, 1)
(5, 3)
```

**Search keyword:** `Spark`

### Processing
- Create a document DataFrame and a link DataFrame.
- Calculate PageRank over 10 iterations using damping factor 0.85.
- Tokenize document text.
- Generate term-frequency features using `HashingTF`.
- Calculate TF-IDF values using `IDF`.
- Find documents containing the search keyword.
- Combine normalized keyword relevance and PageRank using equal weights (0.5 each) to calculate a final score.

### Output
The notebook code displays PageRank scores, TF-IDF vectors, matching documents, and combined relevance/PageRank scores when executed. These cells do not have captured output tables in the uploaded notebook, so no numerical result table is reproduced here.

---

# Requirements and Execution

## General requirements
- Python 3
- Google Colab or a local Jupyter Notebook environment
- Internet connection for installing packages and connecting to MongoDB Atlas
- MongoDB Atlas account and database access for Module 3
- A configured Hadoop installation for real HDFS execution in Module 2; otherwise its notebook uses local simulation mode

## Python dependencies

Module 2:
```bash
# Uses Python standard library; Hadoop is optional for real HDFS mode.
```

Module 3:
```bash
pip install pymongo dnspython certifi
```

Modules 4 and 5:
```bash
pip install pyspark
```

## Running the notebooks
1. Open the relevant `.ipynb` file in Google Colab or Jupyter Notebook.
2. Install the dependencies required by that module.
3. Configure any external service connection details, such as MongoDB Atlas.
4. Run notebook cells in order.
5. Review the output below each cell.

---

# Suggested GitHub Repository Structure

```text
Big-Data-Lab/
│
├── README.md
│
├── Module-2/
│   └── m2(1).ipynb
│
├── Module-3/
│   └── connect_M3_MongoDB_Programs_.ipynb
│
├── Module-4/
│   └── M4.ipynb
│
└── Module-5/
    └── M5.ipynb
```

You can keep the notebook filenames as they are, or rename them to simpler names and update the links in this README accordingly.

---

# Important Notes

1. **MongoDB credentials:** The uploaded Module 3 notebook contains a MongoDB Atlas username and password directly in its source code. Do not publish those credentials on GitHub. Rotate/change the exposed password in MongoDB Atlas, remove it from the notebook, and load credentials securely from environment variables before publishing.
2. **HDFS mode:** Module 2's recorded output is from simulated local-folder mode, not a distributed Hadoop cluster.
3. **Generated sample data:** Many inputs are created directly in notebook cells. Separate CSV or text input files are not required for those demonstrations unless you choose to extract them into files.
4. **Streaming output:** Module 5's saved notebook does not include a captured console result table for the fraud detection stream.
5. **PageRank output:** Module 5 contains the PageRank and search-ranking implementation, but the uploaded notebook does not preserve the printed result tables for those cells.
6. **Environment-specific values:** Timestamps, file paths, Spark versions, and MongoDB results may differ when the notebooks are run in another environment.

---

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
