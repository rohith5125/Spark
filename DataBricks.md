## Liquid Clustering
Liquid Clustering is a data optimization technique
in Delta Lake in which we use CLUSTER BY to organize data physically based on the selected clustering columns.

### Interview-ready definition
Liquid Clustering is a data layout optimization technique in Delta Lake that organizes data based on selected clustering columns to improve query performance through data skipping. It provides flexibility to change clustering columns without requiring traditional partitioning or Z-Ordering.

**One important point:** Both City and Department are used as clustering keys together; Databricks doesn't simply put all City records in one place and all Department records in another.

## Medallion Architecture

"Medallion Architecture is a multi-layer data architecture used in Databricks to improve data quality progressively. The Bronze layer stores raw data,the Silver layer performs cleaning and validation, and the Gold layer contains business-ready aggregated data used for reporting and analytics."
