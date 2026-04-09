---

## 🧬 1. Overview: Workflow of Vritra
![fig1_1204](https://github.com/user-attachments/assets/957f8f20-6ade-4d09-ae9e-5c6bf332302c)

**Vritra** consists of two major components:

- **A. Database Construction**: construct a gene-specific protein sequence database for the target gene
- **B. Sequencing Data Analysis**: detect the target gene in metagenomic or metatranscriptomic data and assign reads at the species level (get read![alt](url) count and RPKM tables for the target gene)

---

## 🔁 A. Construction of Vritra Database

The database construction includes three main steps:

### **Step 1 — Initial Dataset Generation**
- Search the *seed sequence* of a target gene against the complete **UniRef90** database  
- Output: **initial raw dataset**

---

### **Step 2 — Core Dataset Identification**
- Retrieve annotated protein sequences from:
  - UniProt (recommanded)
  - InterPro  
- These are treated as **pre-labeled sequences**
- Apply **Label Propagation Algorithm (LPA)**:
  - Expand pre-labeled sequences in **initial raw dataset**  → **core UniRef90s**
  - Remaining sequences in **initial raw dataset** → **decoy dataset**

---

### **Step 3 — Species-level Refinement**
- Map core UniRef90s → corresponding **UniRef100 clusters**
- Perform re-clustering based on:
  - Taxonomy
  - Sequence similarity
- Select representative sequences using:
  - Centroid method **OR**
  - Affinity propagation

📌 **Final Output:**
- Gene-specific reference database =  
  **representative sequences + decoy dataset**

---

## 📊 B. Analysis by Vritra

- Align raw sequencing reads to the reference database
- Remove reads mapped to **decoy dataset**
- Assign remaining reads to best-matching references

📌 **Final Output:**
- Species-resolved abundance tables:
  - Read counts
  - RPKM values

---

## 🧩 Scripts Overview

Vritra includes four core scripts:

| Script | Function |
|------|--------|
| `construct_database.py` | Step 1 & 2: initial dataset + LPA |
| `refine_core_UniRef90s.py` | manual refinement by user |
| `recluster_species_UniRef.py` | Step 3: UniRef100-level clustering |
| `summarize_contribution.py` | Sequencing data analysis |

---

***


# 2. Getting Started

---

## 2.1 Requirements

### 🔧 Software

1. **DIAMOND2** (tested with v2.0.15)  
   https://github.com/bbuchfink/diamond  

---

### 🐍 Python Environment

Tested on **Python 3.6.5**

| Package | Version |
|--------|--------|
| numpy  | 1.19.5 |
| pandas | 1.1.5 |
| Bio    | 1.79   |
| ete3   | 3.1.2  |

---

> ⚠️ **Important**
> - Make sure **DIAMOND2 is added to your PATH**
> - We strongly recommend using a controlled environment (e.g., conda)

---

## 2.2 Installation

- Currently supports **Linux only**

### 📁 Setup

Download all files and place them under a directory (suppose **Dir_Path/Vritra**):

```
Dir_Path/Vritra/
```

Expected structure:

```
Dir_Path/
└── Vritra/
    ├── construct_database.py
    ├── refine_core_UniRef90s.py
    ├── recluster_species_UniRef.py
    └── summarize_contribution.py
```

---

***

# 3. construct_database.py

---

## 🎯 Purpose

Construct a **core UniRef90-based database** for a target gene, which you are interested in.

---

## 🧱 Modules

This script includes:

1. `pre_construct`
2. `annotated_seqs` (recommanded for genes with known annotation)

---

## 3.1 pre_construct

### 📌 Description

This step prepares required resources before database construction:

- Downloads **UniRef90 database**
- Sets up BLAST-related dependencies

---

### ▶️ Example Command
Suppose you download the NCBI blast tool to **Dir_Path/Blast**; download the UniRef90 full database to **Dir_Path/UniRef90_db**.  
After set up the Blast, the path to bin folder of blast (if you use the default version 2.16.0) should be **Dir_Path/Blast/ncbi-blast-2.16.0+/bin**.
Suppose you record all log information in **Dir_Path/test.log**

```bash
blast_folder="Dir_Path/Blast"
uniref90_folder="Dir_Path/UniRef90_db"
log_path="Dir_Path/test.log"

python Dir_Path/Vritra/construct_database.py \
    pre_construct \
    --blast-download-folder ${blast_folder} \
    --uniref90-download-folder ${uniref90_folder} \
    --blast-version 2.16.0 \
    -L ${log_path}
```

---

### ⚙️ Parameters

| Parameter | Description |
|----------|------------|
| `pre_construct` | Specify working mode |
| `--blast-download-folder` | Blast tool downloaded directory |
| `--uniref90-download-folder` | UniRef90_DB downloaded directory |
| `--blast-version` | Specified blast version, default: 2.16.0 |

---

> 💡 **Tip**
> The example command above is all you need for this step. Blast and UniRef90 database will be set up by that command.

---

## 3.2 annotated_seqs 

---

### 📌 When to Use

Use this module when:
- Target gene has known annotations in:
  - UniProt
  - InterPro

👉 This is recommended for **common well-studied genes**

---

### ⚠️ Important

> If you run `annotated_seqs`, you **DO NOT need** to run module 3.3

---

### 🧬 Method Overview

1. Search seed sequence → initial dataset  
2. Retrieve annotated sequences (**pre-labeled**) → used as true positive set  
3. Apply **LPA** of **pre-labeled** sequences in the initial dataset :
   - Generate **core UniRef90s**
   - Define **decoy dataset**

---

### 📥 Required Inputs

You need:

- **Seed sequence**
- **Pre-labeled sequences**

---

## 3.2.1 Seed Sequence

### 📌 Description

- A **single protein sequence** in `.fasta` format
- Ideally:
  - Experimentally validated  
  OR
  - Curated UniProt representative sequence

### Preparation of seed sequence
If you do not have an experimentally validated sequence, the easiest way is to download one from the UniProt curated database.  
https://www.uniprot.org/
Here we take the gene **frc** as an example. You can just download the sequence to a target folder (e.g., Dir_Path/target_gene/frc/), see below:


## 3.2.2 Annotated (pre-labeled) sequence database 
Here we recommend the UniRef database from the UniProt website, which is one of the most complete sequence databases.  

### 📌 Description
- A or two sets of **pre-labeled sequence** in `.fasta` format
- Ideally:
  - UniRef90 annotated sequence set    
  plus (optional but recommended)
  - UniProtKB annotated sequence set

### Preparation of pre-labeled sequence  
We can search the gene/protein name of target gene in the UniRef/UniProtKB database from UniProt website as below (take *frc* as example):  
▶️UniRef
<img width="2000" height="341" alt="2_uniref_annotated" src="https://github.com/user-attachments/assets/7427adb4-fc3f-4f59-abb6-e8ae50fb4f4a" /> 

▶️UniProtKB
<img width="2000" height="609" alt="3_uniprotkb_annotated" src="https://github.com/user-attachments/assets/ee423cc4-0082-4900-b869-7278ac2dc150" />

Then you can simply download these two sequence sets to the target folder **Dir_Path/target_gene/frc/** to get:
**Dir_Path/target_gene/frc/frc_uniref_annotated.fasta**
**Dir_Path/target_gene/frc/frc_uniprotkb_annotated.fasta**

---

### ▶️ Example Command

```bash
gene="frc"
seed_path="Dir_Path/target_gene/frc/frc_seed.fas"
output_dir="Dir_Path/target_gene/frc"
blast_bin_path="Dir_Path/Blast/ncbi-blast-2.16.0+/bin"
uniref90_db="/gpfs/data/lilab/home/zhoub03/software/UniRef_2506/uniref90.fasta"
annotated_uniref="Dir_Path/target_gene/frc/frc_uniref_annotated.fasta"
annotated_uniprotkb="Dir_Path/target_gene/frc/frc_uniprotkb_annotated.fasta"
log_path="Dir_Path/test.log"

python Dir_Path/Vritra/construct_database.py \
    annotated_seqs \
    -g ${gene} \
    -s ${seed_path} \
    -o ${output_dir} \
    -b ${blast_bin_path} \
    -u ${uniref90_db} \
    --annotated-uniref-path ${parent_folder}/${gene}_uniref_annotated.fasta \
    --annotated-uniprotkb-path ${parent_folder}/${gene}_uniprotkb_annotated.fasta \
    -L ${parent_folder}/${gene}_2507/${gene}_construct_database_${date}.log
```

---

### ⚙️ Key Parameters

| Parameter | Description |
|----------|------------|
| `-g` | Gene name |
| `-s` | Seed sequence path |
| `-o` | Output directory |
| `-b` | BLAST bin path |
| `-u` | UniRef90 database built in "pre_construct" |
| `--annotated-uniref-path` | Pre-labeled seq from UniRef |
| `--annotated-uniprotkb-path` | Pre-labeled seq from UniProtKB |
| `-L` | Log file path |

---

Expected output structure:

```
Dir_Path/target_gene/
└── frc/
    ├── 1_blast_initial_set
    ├── 2_dataset_construction_uniprotkb_intermediate
    ├── 2_dataset_construction_by_annotated_seqs_uniprotkb
    └── 2_dataset_construction_by_annotated_seqs
    
```

The files used for the next step are stored in the folder **Dir_Path/target_gene/frc/2_dataset_construction_by_annotated_seqs**.

---

> ⚠️ **Common Pitfall**
> Ensure all database paths are correctly configured before running.

---

***

# 4. refine_core_UniRef90s.py (optional)

---

## 🎯 Purpose

Refine the **core UniRef90-based database** from **Section 3. construct_database.py** by the user's domain knowledge.

---

## 🧱 Modules

This script includes:

1. `refine`

---

## 4.1 refine

### 📌 Description
Since the current protein nomenclature is inconsistent and lacks standardization,  
in this step, users can manually curated the protein names from last step to select or exclude protein names.  

### Preparation of revised file of protein names
Suppose you work on the example gene **frc** above, for which the folder is **Dir_Path/target_gene/frc/**
You should find the summary of sequence number of each protein name in the file under this path:  
**Dir_Path/target_gene/frc/2_dataset_construction_by_annotated_seqs/frc_pre_labeled_and_new_labeled_func_summary.txt**  
Then, you can set up **two new file under the same folder**, e.g.:  
1. For protein names you are very confident that **all sequences with that name should be included**,  
you can put the rows containing those protein names in the new file below:  
**Dir_Path/target_gene/frc/2_dataset_construction_by_annotated_seqs/frc_expand.txt**   

2. For protein names you are **not ** sure whether all sequences with that name should be included,  
but you **do not** think all of them should be excluded, you can put the rows containing those protein names in the new file below:  
**Dir_Path/target_gene/frc/2_dataset_construction_by_annotated_seqs/frc_identified.txt**  

3. For protein names that **should definitely be excluded**, **do not** put the rows containing those names in those two files.  

---

### ▶️ Example Command

Suppose you record all log information in **Dir_Path/test.log**

```bash
gene="frc"
gene_dir="Dir_Path/target_gene/frc"
log_path="Dir_Path/test.log"

python Dir_Path/Vritra/refine_core_UniRef90s.py \
    refine \
    -g ${gene} \
    -c ${gene_dir}/dataset_construction_by_annotated_seqs \
    -o ${gene_dir}/dataset_construction_refined \
    -e ${gene_dir}/dataset_construction_by_annotated_seqs/${gene_name}_expand.txt \
    -i ${gene_dir}/dataset_construction_by_annotated_seqs/${gene_name}_identified.txt \
    -L ${log_path}
```

---

### ⚙️ Parameters

| Parameter | Description |
|-----------|-------------|
| `-g` | Gene name |
| `-c` | Directory of the dataset generated in the previous step |
| `-o` | Output directory for refined results in this step |
| `-e` | Rows of protein names to be confidently included |
| `-i` | Rows of protein names with uncertain inclusion status |
| `-L` | Log file path |
---

> 💡 **Tip**
> For protein names that **should definitely be excluded**, **do not** put the rows containing those names in those two files.  

Expected output structure:

```
Dir_Path/target_gene/
└── frc/
    ├── 1_blast_initial_set
    ├── 2_dataset_construction_uniprotkb_intermediate
    ├── 2_dataset_construction_by_annotated_seqs_uniprotkb
    └── 2_dataset_construction_by_annotated_seqs
    └── 3_dataset_construction_refined
```

The files used for the next step are stored in the folder **Dir_Path/target_gene/frc/3_dataset_construction_refined**.

---