COPY INTO provides SQL engineers an idempotent option to incrementally ingest data from external systems

Note that this operation does have some expectations:

Data schema should be consistent
Duplicate records should try to be excluded or handled downstream
This operation is potentially much cheaper than full table scans for data that grows predictably.

**We want to capture new data but not re-ingest files that have already been read. We can use COPY INTO to perform this action.**

The first step is to create an empty table. We can then use COPY INTO to infer the schema of our existing data and copy data from new files that were added since the last time we ran COPY INTO.

<img width="467" alt="image" src="https://github.com/user-attachments/assets/578765b9-a78f-4243-9b3d-20e632c56098" />

above table is created with no column

COPY INTO loads data from data files into a Delta table. This is a retriable and idempotent operation, **meaning that files in the source location that have already been loaded are skipped.**

<img width="374" alt="image" src="https://github.com/user-attachments/assets/e790e226-83fc-4f4e-aaf0-d70a332f190e" />

<img width="484" alt="image" src="https://github.com/user-attachments/assets/351b5f39-568f-417a-958f-d77b1280febd" />
