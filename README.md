# Fujifilm Instax Sales Data Warehouse

This project is an implementation of a Data Warehouse system designed to analyze Fujifilm Instax product sales transaction data. The project encompasses data modeling (Star Schema), the Extract, Transform, Load (ETL) process using Pentaho Data Integration, and the execution of business analysis queries and OLAP operations on a MySQL database.

## Technologies Used

- **ETL Tool:** Pentaho Data Integration (PDI / Kettle)
- **Database Engine:** MySQL 8.0
- **Data Modeling:** Star Schema
- **Query Language:** SQL

## Dataset

The data utilized consists of Fujifilm Instax sales transactions with the following characteristics:

- **Time Range:** May 2022 to February 2025 (1,096 unique days)
- **Total Transactions:** 12,334 data rows
- **Initial Data Source:** `instax_sales_transaction_data.csv`

## Data Modeling (Star Schema)

```
                    ┌──────────────────┐
                    │   dim_waktu      │
                    │──────────────────│
                    │ PK waktu_id      │
                    │    tanggal       │
                    │    tahun         │
                    │    bulan         │
                    │    hari          │
                    └────────┬─────────┘
                             │
┌──────────────────┐         │         ┌──────────────────┐
│   dim_produk     │         │         │   dim_toko       │
│──────────────────│         │         │──────────────────│
│ PK produk_id     │         │         │ PK toko_id       │
│    kategori      │         │         │    lokasi_toko   │
│    nama_produk   │         │         └────────┬─────────┘
└────────┬─────────┘         │                  │
         │          ┌────────┴──────────┐        │
         │          │  fakta_penjualan  │        │
         └──────────│───────────────────│────────┘
                    │ PK penjualan_id   │
                    │ FK produk_id      │
                    │ FK toko_id        │
                    │ FK pembayaran_id  │
                    │ FK waktu_id       │
                    │    harga_satuan   │
                    │    qty            │
                    │    diskon_idr     │
                    │    total_penjualan│
                    └────────┬──────────┘
                             │
                    ┌────────┴──────────┐
                    │  dim_pembayaran   │
                    │───────────────────│
                    │ PK pembayaran_id  │
                    │    metode_bayar   │
                    └───────────────────┘
```
The `dw_instax` database is structured using a Star Schema, consisting of one fact table and four dimension tables:

- **Fact Table:** `fakta_penjualan` (stores quantitative metrics such as unit price, quantity, discount, and total sales).
- **Dimension Tables:**
  - `dim_waktu`: Stores date, year, month, and day attributes.
  - `dim_produk`: Stores product category and name attributes.
  - `dim_toko`: Stores sales location/platform (Online/Offline).
  - `dim_pembayaran`: Stores the payment methods used by customers.

## ETL Process (Extract, Transform, Load)

The data migration and transformation process is orchestrated using Pentaho Data Integration. This process is divided into several files:

- `etl_dimensi.ktr`: Transformation to extract and load data into all dimension tables.
- `etl_fakta_penjualan.ktr`: The main transformation to read CSV data, perform data cleansing (such as handling _null_ values for discounts), perform reference ID lookups (_Database Lookup_), and load the results into the `fakta_penjualan` table.
- `job_etl_instax.kjb`: The _Job_ that manages the transformation execution sequence to ensure that dimension tables are loaded first before the fact table.

## Business Analysis and OLAP Operations

The data stored in the Data Warehouse is analyzed using advanced SQL queries to generate business insights. Some of the analyses performed include:

1.  Top five best-selling products based on total revenue.
2.  Monthly revenue trends for a specific year.
3.  Total sales comparison between Online and Offline channels.
4.  Most favored payment methods based on the number of units sold.
5.  Product categories with the highest average discount.

Furthermore, this project demonstrates the five fundamental OLAP operations:

- **Slice:** Filtering data on a single dimension.
- **Dice:** Filtering data on multiple dimensions.
- **Drill Down:** Analyzing data from high aggregation down to lower details.
- **Roll Up:** Summarizing data from a detailed level up to higher aggregation.
- **Pivot:** Rotating the data orientation from rows to columns.

Full details of the SQL syntax for analysis queries and OLAP operations can be found in the documents within the `source/` directory.

## Directory Structure

```text
instax-sales-dw/
├── Data/                   # Raw and processed data storage directory (CSV)
├── image/                  # Screenshots of architecture, ETL, star schema, and visualization
├── source/                 # Technical documents, query analysis, and reports
├── sql/                    # SQL scripts for table initialization (DDL & DML)
├── README.md               # Main project documentation
├── etl_dimensi.ktr         # Pentaho Transformation file for Dimensions
├── etl_fakta_penjualan.ktr # Pentaho Transformation file for Facts
└── job_etl_instax.kjb      # Pentaho Job file for orchestration
```

## How to Run the Project

1.  **Database Preparation:**
    - Execute the SQL script located in the `sql/dw_instax.sql` folder on MySQL version 8.0 or later. This script will create the database schema structure and its contents if any.
2.  **Pentaho Connection Configuration:**
    - Open Pentaho Data Integration (Spoon).
    - Ensure that the database connection within the Pentaho transformation files is adjusted to your local MySQL server configuration (Hostname, Database Name, Username, and Password).
3.  **ETL Execution:**
    - Open the `job_etl_instax.kjb` file using Pentaho Spoon.
    - Run the _Job_ to initiate the ETL process, which will automatically load the dimension tables first, followed by the fact table based on the source files in the `Data/` folder.
4.  **Data Analysis:**
    - Once the ETL process finishes without errors, you can execute the queries provided in the `source/Query_Analysis.md` document using an SQL client (e.g., MySQL Workbench or DBeaver) to view the data analysis results.
