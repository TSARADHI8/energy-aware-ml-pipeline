# Energy-Aware Data Cleaning Pipelines for Machine Learning

**PS26 - Sustainable Data | Group SD-A-05**
University of Europe for Applied Sciences

## Pipeline Versions
| Version | Description |
|---------|-------------|
| V1 - Baseline | CSV load, loop encoding, no caching |
| V2 - Parquet Cache | Cleaned data cached as Parquet |
| V3 - Vectorized | Parquet + pandas get_dummies |
| V4 - Full Optimization | Parquet + vectorized + joblib checkpoint |

## Tools
Python 3.10, Google Colab, pandas, scikit-learn, CodeCarbon, tracemalloc, joblib, pyarrow

## Dataset
NYC Yellow Taxi Trip Records - January 2023
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

## Group Members
| No. | Name | Matriculation |
|-----|------|--------------|
| 1 | Manoj Kumar Gurugubilli | 87197869 |
| 2 | Tulasi Pardhasaradhi | 56962186 |
| 3 | Akash Reddy Maktal | 89928105 |
| 4 | Kalam Kiran Kumar Reddy | 90763982 |
| 5 | Sohail Hussain Shaik Khaja | 82022509 |
