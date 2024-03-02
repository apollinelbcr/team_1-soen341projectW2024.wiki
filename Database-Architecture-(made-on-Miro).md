## Overview

<img width="569" alt="Database - Rentify" src="https://github.com/apollinelbcr/team_1-soen341projectW2024/assets/51494218/51af3faf-3f2e-48f0-a2c3-5f64bd31f89c">

## Considerations
Normalization is a crucial process in database design aimed at minimizing data redundancy and dependency. The normalization process involves organizing the attributes and tables of a relational database to minimize redundancy and dependency. There are four main normalization forms, each building upon the previous one, designed to eliminate different types of anomalies that can occur in a database.

The database structure is respecting the 4 normalization forms, which are:
* **First Normal Form (1NF):** each attribute in a table must have atomic values, meaning each value in a column should be indivisible. This form ensures that each column contains only a single value, and it disallows multi-valued or composite attributes.
* **Second Normal Form (2NF):** builds upon 1NF and ensures that no partial dependency exists in a table. To achieve 2NF, a table must be in 1NF and all non-prime attributes (attributes not part of any candidate key) should be fully functionally dependent on the entire primary key.
* **Third Normal Form (3NF):** builds upon 2NF and ensures that no transitive dependency exists in a table. To achieve 3NF, a table must be in 2NF and all non-prime attributes should be functionally dependent only on the primary key and not on other non-prime attributes.
* **Boyce-Codd Normal Form (BCNF):** stronger version of 3NF and is achieved when every determinant in a table is a candidate key. It eliminates all anomalies related to functional dependencies by ensuring that every non-trivial functional dependency in the table is a dependency on a superkey.

## Records of the vehicles in database
* [Here](https://github.com/apollinelbcr/team_1-soen341projectW2024/blob/kaoutar98-patch-2-1/Sprint_2/vehicles.csv) before merging the changes to main
* After merging the changes, the csv file can be found under: Sprint 2 > vehicles.csv