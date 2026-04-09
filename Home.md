---

## 🧬 1. Overview: Workflow of Vritra
![fig1_1204](https://github.com/user-attachments/assets/957f8f20-6ade-4d09-ae9e-5c6bf332302c)

**Vritra** consists of two major components:

- **A. Database Construction**: construct gene-specific protein sequence database for the target gene
- **B. Sequencing Data Analysis**: detect the target gene in metagenomic or metatranscriptomic data and assign reads at species level (get reads count and RPKM tables for the target gene)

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
2. `annotated_seqs`

---

## 3.1 pre_construct

### 📌 Description

This step prepares required resources before database construction:

- Downloads **UniRef90 database**
- Sets up BLAST-related dependencies

---

### ▶️ Example Command

```bash
python Dir_Path/Vritra/construct_database.py \
    pre_construct \
    --blast-download-folder Dir_Path/Blast \
    --uniref90-download-folder XXX/UniRef90_db \
    --blast-version 2.16.0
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
> XXX

---

## 3.2 annotated_seqs 

---

### 📌 When to Use

Use this module when:
- Target gene has known annotations in:
  - UniProt
  - InterPro

👉 This is recommended for **most well-studied genes**

---

### ⚠️ Important

> If you run `annotated_seqs`, you **DO NOT need** to run module 3.3

---

### 🧬 Method Overview

1. Search seed sequence → initial dataset  
2. Retrieve annotated sequences (**pre-labeled**)  
3. Apply **LPA**:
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

---

### ▶️ Example Command

```bash
python Dir_Path/Vritra/construct_database.py \
    annotated_seqs \
    -g ${gene} \
    -s ${seed_path} \
    -t prot \
    -o ${parent_folder}/${gene}_2507 \
    -b /path/to/blast/bin \
    -d uniprot \
    -u ${uniref90_db} \
    -l ${parent_folder}/${gene}_uniref_annotated.fasta \
    --annotated-uniprotkb-path ${parent_folder}/${gene}_uniprotkb_annotated.fasta \
    -L ${parent_folder}/${gene}_2507/${gene}_construct_database_${date}.log
```

---

### ⚙️ Key Parameters

| Parameter | Description |
|----------|------------|
| `-g` | Gene name |
| `-s` | Seed sequence path |
| `-t` | Sequence type (e.g., `prot`) |
| `-o` | Output directory |
| `-b` | BLAST executable path |
| `-u` | UniRef90 database |
| `-l` | Annotated UniRef sequences |
| `--annotated-uniprotkb-path` | UniProtKB annotation file |
| `-L` | Log file |

---

> ⚠️ **Common Pitfall**
> Ensure all database paths are correctly configured before running.

---

***