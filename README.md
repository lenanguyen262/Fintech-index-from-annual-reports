# 📊 FinTech Index from Annual Reports

This project extracts, processes, and analyzes **annual reports (PDF/DOCX)** to compute a **FinTech Index (FTI)** based on keyword frequency related to financial technology.

It supports both **text-based PDFs** and **scanned PDFs (via OCR)**, enabling robust analysis across different document formats.

---

## 🚀 Features

### 1. 📄 PDF Classification (Text vs Scan)

* Automatically detects whether a PDF is:

  * `text` (extractable text)
  * `scan_like` (image-based, requires OCR)
* Uses sampling strategy across multiple pages
* Outputs classification report to CSV

---

### 2. 🔍 Smart Document Reading

* Supports:

  * `.pdf` (via PyPDF2)
  * `.docx`
* Automatically falls back to **OCR (Tesseract)** if:

  * Extracted text is too short
* OCR supports:

  * Vietnamese 🇻🇳
  * English 🇺🇸

---

### 3. 🇻🇳 Vietnamese Text Normalization

* Removes accents (diacritics)
* Converts to lowercase
* Cleans whitespace
* Ensures consistent keyword matching

---

### 4. 🧠 FinTech Keyword Engine

The system scans reports using predefined keyword groups:

#### Input Technology (FTII)

* AI (Artificial Intelligence)
* Blockchain
* Cloud Computing
* Big Data

#### Output Applications (FTOI)

* Digital Payments
* Online Lending / Allocation
* Risk Management
* Digital Banking Channels

---

### 5. 📈 FinTech Index Calculation

For each report:

* Counts keyword occurrences
* Applies **log transformation**:

  ```
  log(1 + count)
  ```
* Normalizes by document length
* Aggregates into:

  * `FTII` (Input Index)
  * `FTOI` (Output Index)
  * `FTI` (Final FinTech Index)

---

### 6. 📊 Data Processing Pipeline

Pipeline flow:

```
PDF Folder
   ↓
Classify (text / scan)
   ↓
Extract Text (PyPDF2 / OCR)
   ↓
Normalize Text
   ↓
Keyword Counting
   ↓
Log Aggregation
   ↓
Min-Max Scaling
   ↓
Final FTI Panel Dataset
```

---

### 7. 📁 Output Files

The system generates multiple CSV files:

#### Per Report:

* `*_keywords_detail_log.csv` → keyword-level detail
* `*_fti_log_basic.csv` → aggregated scores

#### Master Files:

* `ALL_keywords_detail_log.csv`
* `ALL_fti_log.csv`

#### Final Outputs:

* `FinTech_index_panel.csv`
* `FinTech_index_panel_balanced.csv` (full bank-year grid)
* `FinTech_index_panel_imputed_mean.csv` (missing values filled)

#### Logs:

* `error_log.csv` → failed processing files

---

## ⚙️ Installation

```bash
pip install pymupdf pytesseract python-docx pandas PyPDF2 pillow
```

⚠️ You must install **Tesseract OCR** separately:

```
https://github.com/tesseract-ocr/tesseract
```

Update path in code if needed:

```python
pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"
```

---

## ▶️ Usage

### Step 1: Classify PDFs

```python
scan_reports_type(root_dir, output_csv)
```

### Step 2: Run FinTech Analysis

```python
run_text_reports_from_csv(types_csv, outdir)
```

### Step 3: Build Final Index

```python
build_final_fti(outdir)
```

---

## 📌 Input Requirements

* File naming format:

```
<bank_code> <year>.pdf
Example: VCB 2022.pdf
```

* Directory structure:

```
BaoCaoThuongNien/
│
├── VCB 2022.pdf
├── TCB 2021.pdf
└── ...
```

---

## 🧪 Error Handling

* Missing files → logged
* OCR failures → fallback to extracted text
* Processed files are skipped automatically
* All errors saved in `error_log.csv`

---

## 📊 Use Cases

* Financial research
* Digital transformation analysis
* Banking innovation benchmarking
* Academic thesis / data science projects

---

## 🧠 Key Strengths

* Handles **real-world messy PDFs**
* Supports **Vietnamese NLP**
* Fully automated pipeline
* Scalable for large datasets
* Produces structured panel data

---

## 📌 Future Improvements

* Add NLP models (BERT, topic modeling)
* Improve keyword dictionary
* Build dashboard visualization
* Parallel processing for speed

