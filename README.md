<div align="center">

# PySpark RDD Projects

### Industry-Focused Data Analytics with Apache Spark Resilient Distributed Datasets

A portfolio of ten analytics projects that apply PySpark's RDD API to realistic business problems in banking, e-commerce, insurance, logistics, retail, streaming and more.

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/RadhikaDeshpande1010/pyspark-rdd-project-main)](https://github.com/RadhikaDeshpande1010/pyspark-rdd-project-main/commits/master)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Projects](#projects)
- [Core Concepts Demonstrated](#core-concepts-demonstrated)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Typical Workflow](#typical-workflow)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

**PySpark RDD Projects** is a collection of hands-on data analytics case studies built with Apache Spark's **Resilient Distributed Dataset (RDD)** API. Each project takes on a different industry and turns its raw data into business insights using distributed transformations and actions.

The repository is intended for:

- **Data engineering learners** who want practical experience with Spark's core abstraction
- **Job seekers** preparing for data engineering and big data interviews
- **Practitioners** looking for reference implementations of common RDD patterns

---

## Key Features

| Feature | Description |
|---|---|
| **Domain diversity** | Ten projects covering ten distinct industries |
| **RDD-first approach** | Builds a solid grounding in Spark's low-level API before moving to DataFrames |
| **Business-oriented** | Each project answers real analytical questions, such as revenue, churn, performance and trends |
| **Self-contained modules** | Each project lives in its own folder and can be run on its own |

---

## Projects

| No. | Project | Domain | Example Analytical Focus |
|:---:|---------|--------|--------------------------|
| 01 | [Banking Analytics](pyspark-rdd-project-main/Banking_Analytics) | Financial Services | Transaction volumes, account activity, high-value customers |
| 02 | [E-commerce Order Analytics](pyspark-rdd-project-main/Ecommerce_Order_Analytics) | Online Retail | Order trends, top products, revenue by category |
| 03 | [Food Delivery Analytics](pyspark-rdd-project-main/Food_Delivery_Analytics) | Food Tech | Restaurant performance, delivery times, popular cuisines |
| 04 | [HR Analytics](pyspark-rdd-project-main/HR_Analytics) | Human Resources | Headcount, salary distribution, department-level metrics |
| 05 | [Insurance Analytics](pyspark-rdd-project-main/Insurance_Analytics) | Insurance | Policy distribution, claims analysis, premium insights |
| 06 | [Logistics Analytics](pyspark-rdd-project-main/Logistics_Analytics) | Supply Chain | Shipment tracking, route efficiency, delivery performance |
| 07 | [Manufacturing Analytics](pyspark-rdd-project-main/Manufacturing_Analytics) | Manufacturing | Production output, defect rates, machine utilization |
| 08 | [Retail Store Analytics](pyspark-rdd-project-main/Retail_Store_Analytics) | Brick-and-Mortar Retail | Store-wise sales, inventory movement, best sellers |
| 09 | [Streaming Analytics](pyspark-rdd-project-main/Streaming_Analytics) | Media & Entertainment | Viewer engagement, content popularity, watch time |
| 10 | [Travel Booking Analytics](pyspark-rdd-project-main/Travel_Booking_Analytics) | Travel & Hospitality | Booking trends, popular destinations, cancellation patterns |

---

## Core Concepts Demonstrated

The projects together cover the essential building blocks of RDD programming:

| Category | Operations |
|----------|------------|
| **RDD Creation** | `textFile()`, `parallelize()` |
| **Transformations** | `map()`, `flatMap()`, `filter()`, `distinct()`, `union()` |
| **Pair RDD Operations** | `reduceByKey()`, `groupByKey()`, `mapValues()`, `sortByKey()`, `join()` |
| **Actions** | `collect()`, `count()`, `take()`, `top()`, `reduce()`, `countByKey()` |
| **Performance** | `cache()`, `persist()`, partitioning, lazy evaluation |
| **Data Handling** | Parsing CSV records, removing headers, handling malformed rows |

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.8+ |
| Processing Engine | Apache Spark (PySpark) |
| Core API | Resilient Distributed Datasets (RDD) |
| Runtime | Java 8 / 11 / 17 (required by Spark) |
| Development Environment | PyCharm / Jupyter Notebook / Databricks |

---

## Getting Started

### Prerequisites

- Python 3.8 or later
- Java Development Kit (JDK) 8, 11 or 17
- `pip` package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/RadhikaDeshpande1010/pyspark-rdd-project-main.git
cd pyspark-rdd-project-main

# Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate

# Install PySpark
pip install pyspark
```

### Verify the Setup

```python
from pyspark import SparkContext

sc = SparkContext("local[*]", "SetupCheck")
print(sc.parallelize([1, 2, 3, 4, 5]).sum())   # Expected output: 15
sc.stop()
```

### Run a Project

Go to any project folder and run its script or notebook. For example:

```bash
cd pyspark-rdd-project-main/Banking_Analytics
spark-submit <script_name>.py
```

> **Note:** The projects can also be run in **Databricks Community Edition** or **Google Colab** (after `pip install pyspark`) without a local Spark installation.

---

## Repository Structure

```
pyspark-rdd-project-main/
├── README.md
└── pyspark-rdd-project-main/
    ├── Banking_Analytics/
    ├── Ecommerce_Order_Analytics/
    ├── Food_Delivery_Analytics/
    ├── HR_Analytics/
    ├── Insurance_Analytics/
    ├── Logistics_Analytics/
    ├── Manufacturing_Analytics/
    ├── Retail_Store_Analytics/
    ├── Streaming_Analytics/
    └── Travel_Booking_Analytics/
```

Each project folder contains its dataset and the PySpark code for that domain's analysis.

---

## Typical Workflow

Every project follows a consistent analytics pipeline:

```mermaid
flowchart LR
    A[Raw Data] --> B[Load into RDD]
    B --> C[Clean and Parse]
    C --> D[Transform]
    D --> E[Aggregate]
    E --> F[Business Insights]
```

1. **Ingest:** load raw data files into an RDD.
2. **Clean:** remove headers, split records and filter out invalid rows.
3. **Transform:** map records into key-value pairs for analysis.
4. **Aggregate:** apply operations such as `reduceByKey()` and `sortBy()` to compute metrics.
5. **Report:** collect and present the results as business insights.

---

## Roadmap

- [ ] Rebuild each project with the **Spark DataFrame API** and **Spark SQL** for comparison
- [ ] Add data visualizations of the key insights
- [ ] Include sample output and result summaries in each project folder
- [ ] Add performance benchmarks (RDD vs DataFrame)
- [ ] Add a **Spark Structured Streaming** version of the Streaming Analytics project

---

## Contributing

Contributions that improve the quality, accuracy or scope of these projects are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Describe your change"`
4. Push the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request with a clear description of the change.

To report an error or suggest an improvement, please [open an issue](https://github.com/RadhikaDeshpande1010/pyspark-rdd-project-main/issues).

---

## Author

**Radhika Deshpande**

- GitHub: [@RadhikaDeshpande1010](https://github.com/RadhikaDeshpande1010)
- LinkedIn: [linkedin.com/in/YOUR-LINKEDIN-ID](https://www.linkedin.com/in/YOUR-LINKEDIN-ID)

If you find this repository useful, please consider giving it a star to support the project.
