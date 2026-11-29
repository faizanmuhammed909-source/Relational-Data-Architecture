\# Data Warehouse Naming Conventions



This document outlines the naming conventions for schemas, tables, views, columns, and other objects in the Data Warehouse, ensuring clarity and consistency for all stakeholders.

\---



\## Table of Contents



1\. \[General Principles](#general-principles)

2\. \[Table Naming Conventions](#table-naming-conventions)

&#x20;  - \[Bronze Layer](#bronze-layer)

&#x20;  - \[Silver Layer](#silver-layer)

&#x20;  - \[Gold Layer](#gold-layer)

3\. \[Column Naming Conventions](#column-naming-conventions)

&#x20;  - \[Surrogate Keys](#surrogate-keys)

&#x20;  - \[Technical Columns](#technical-columns)

4\. \[Stored Procedure Naming Conventions](#stored-procedure-naming-conventions)



\---



\## General Principles



\- \*\*Naming Style\*\*: Use `snake\_case` for all names, with lowercase letters and underscores (`\_`) to separate words.

\- \*\*Language\*\*: All names must be in English.

\- \*\*Reserved Words\*\*: Avoid using SQL reserved words as object names.



\---



\## Table Naming Conventions



\### Bronze Layer

\- Table names must start with the source system name and retain the original table name from the source system.

\- \*\*Format\*\*: `<sourcesystem>\_<entity>`  

&#x20; - `<sourcesystem>`: Name of the source system (e.g., `crm`, `erp`).  

&#x20; - `<entity>`: Exact table name from the source system.  

&#x20; - \*\*Example\*\*: `crm\_customer\_info` → Represents customer information from the CRM system.



\### Silver Layer

\- Table names must start with the source system name and retain the original table name from the source system.

\- \*\*Format\*\*: `<sourcesystem>\_<entity>`  

&#x20; - `<sourcesystem>`: Name of the source system (e.g., `crm`, `erp`).  

&#x20; - `<entity>`: Exact table name from the source system.  

&#x20; - \*\*Example\*\*: `crm\_customer\_info` → Represents customer information from the CRM system.



\### Gold Layer

\- Table names must use meaningful, business-aligned names and start with a category prefix.

\- \*\*Format\*\*: `<category>\_<entity>`  

&#x20; - `<category>`: Describes the table's role, such as `dim` (dimension) or `fact` (fact table).  

&#x20; - `<entity>`: Descriptive name of the table, aligned with the business domain (e.g., `customers`, `products`, `sales`).  

&#x20; - \*\*Examples\*\*:

&#x20;   - `dim\_customers` → Dimension table for customer data.  

&#x20;   - `fact\_sales` → Fact table containing sales transactions.  



\#### Category Prefixes



| Prefix      | Description                       | Examples                              |

|-------------|-----------------------------------|---------------------------------------|

| `dim\_`      | Dimension table                  | `dim\_customer`, `dim\_product`         |

| `fact\_`     | Fact table                       | `fact\_sales`                          |

| `report\_`   | Report table                     | `report\_customers`, `report\_sales\_monthly` |



\---



\## Column Naming Conventions



\### Surrogate Keys  

\- Primary keys in dimension tables must use the suffix `\_key`.

\- \*\*Format\*\*: `<table\_name>\_key`  

&#x20; - `<table\_name>`: Refers to the name of the table or entity the key belongs to.  

&#x20; - `\_key`: Suffix indicating that the column is a surrogate key.  

&#x20; - \*\*Example\*\*: `customer\_key` → Surrogate key in the `dim\_customers` table.



\### Technical Columns

\- Technical columns must start with the prefix `dwh\_`, followed by a descriptive name indicating the column's purpose.

\- \*\*Format\*\*: `dwh\_<column\_name>`  

&#x20; - `dwh`: Prefix reserved for system-generated metadata.  

&#x20; - `<column\_name>`: Descriptive name indicating the column's purpose.  

&#x20; - \*\*Example\*\*: `dwh\_load\_date` → System-generated column storing the date when the record was loaded.



\---



\## Stored Procedure Naming Conventions



\- Stored procedures used for loading data must follow the naming pattern:

\- \*\*Format\*\*: `load\_<layer>`  

&#x20; - `<layer>`: Represents the layer being loaded, such as `bronze`, `silver`, or `gold`.  

&#x20; - \*\*Examples\*\*:

&#x20;   - `load\_bronze` → Stored procedure for loading data into the Bronze layer.

&#x20;   - `load\_silver` → Stored procedure for loading data into the Silver layer.



\---





