# 4SF25CI005_AbhiramB
Real worls project
# US Road Accident Analysis Using PySpark

**Repository:** `<YOUR_USN>_PySpark_US_Accidents`  
**Environment:** Google Colab (Apache Spark / PySpark)  
**Author:** `<Your Name>` (`<Your USN>`)

---

## 1. Problem Statement
This mini-project demonstrates large-scale real-world data engineering using **Apache Spark (PySpark)**. Using a multi-gigabyte CSV dataset of US road accidents, the pipeline performs initial exploration, corrupted-record detection, explicit schema validation, data quality checks, null handling, duplicate removal, meaningful feature engineering/transformations, and final storage in the columnar **Parquet** format.

---

## 2. Dataset Description
* **Dataset Name:** US Accidents (2016–2023)
* **Source URL:** [Download CSV from Hugging Face](https://huggingface.co/datasets/ch1khang/us-accidents-2016-2023/resolve/main/US_Accidents_March23.csv?download=true)
* **Original File Format:** Single CSV file (`US_Accidents_March23.csv`)
* **Original File Size:** **1.80 GB**
* **Original Total Records:** **4,968,868**
* **Original Total Columns:** **46**

> **Note:** The raw CSV dataset is not uploaded to this repository due to its large file size. Please use the source URL above to download it.

### Key Columns Used
| Column | Purpose |
| :--- | :--- |
| `ID` | Unique accident identifier |
| `Source` | Data source provider |
| `Severity` | Accident severity rating (`1` = low to `4` = severe) |
| `Start_Time` / `End_Time` | Timestamps for start and end of traffic impact |
| `Start_Lat` / `Start_Lng` | GPS coordinates of the accident location |
| `Distance(mi)` | Length of road extent affected by the accident |
| `City` / `State` | Location details |
| `Temperature(F)`, `Humidity(%)`, `Visibility(mi)` | Weather conditions at the time of the accident |
| `Weather_Condition` | Descriptive weather state (e.g., Clear, Rain, Overcast) |

---

## 3. Steps Performed

1. **Environment Setup:** Installed `pyspark` in Google Colab and initialized a `SparkSession` with `spark.driver.memory` set to `6g`.
2. **Dataset Inspection:** Measured the CSV size (`1.80 GB`), loaded it with `header=true` and `inferSchema=true`, counted **4,968,868 rows** and **46 columns**, and inspected the inferred schema and sample records.
3. **Corrupted Record Detection:** Read the CSV using `mode="PERMISSIVE"` and `columnNameOfCorruptRecord="_corrupt_record"`. **0 corrupted records** were found.
4. **Schema Validation & Creation:** Defined a custom `StructType` schema using appropriate Spark data types (`StringType`, `IntegerType`, `DoubleType`, `TimestampType`) to enforce type safety and avoid repeated schema inference.
5. **Data Quality Checks:** Counted null values across every column and computed descriptive statistics (`count`, `mean`, `stddev`, `min`, `max`) using `.describe()`.
6. **Data Transformations:** Applied 10+ PySpark transformations (listed below).
7. **Null Value Handling:** Replaced missing categorical values (`City`, `Weather_Condition`) and numeric weather readings with justified defaults using `.fillna()`.
8. **Duplicate Removal:** Checked and deduplicated records by `ID` using `.dropDuplicates(["ID"])`.
9. **Final Validation:** Verified final row count (**4,958,308**), column count (**19**), schema, and sample records.
10. **Parquet Output & Verification:** Saved the processed DataFrame to Parquet format (`/content/us_accidents_processed.parquet`), verified the generated partition files (**227 MB total**, Snappy-compressed across 8 part files + `_SUCCESS`), and read it back into Spark to confirm the exact row count (**4,958,308**).

---

## 4. Data Transformations Applied
| # | Transformation | PySpark Method | Purpose |
| :--- | :--- | :--- | :--- |
| 1 | Column Renaming | `.withColumnRenamed()` | Standardized names (`distance_mi`, `temperature_f`, `humidity_pct`, `visibility_mi`) to remove spaces/special characters |
| 2 | Date Extraction | `F.year()`, `F.month()` | Extracted `year` and `month` from `Start_Time` for temporal analysis |
| 3 | Calculated Column | `.withColumn()`, `F.unix_timestamp()` | Computed `duration_mins` (accident
