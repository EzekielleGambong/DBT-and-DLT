# DBT-and-DLT
Step-by-step guide on how to ingest and transform the data using a custom dataset.

## Step 1: Add Your New Dataset
-Look for CSV file/dataset. Create a  folder inside the dlt and insert there the data      
├── dlt/
│   └──datasets/
│     └── newdata.csv  
├── dbt/
├── clickhouse/
└── compose.yaml

## Step 2: Create a New dlt Pipeline to Load the Data
1. Create a new Python script inside the dlt/extract-loads/ directory. Let's call it dlt-dataset-pipeline.py.

2. Write the pipeline code. add the following code to your new dlt-dataset-pipeline.py script. This script reads newdata.csv and loads it into a table called newdt_yourname in the raw database.

```
import dlt
import pandas as pd

STUDENT_NAME = "ez" <-- IMPORTANT: Change this to your name/alias

@dlt.resource(name=f"covid19_{STUDENT_NAME}")
def get_newdata_data():
    """
    """
    file_path = "/var/dlt/datasets/covid19_data.csv" <-- this is the path of csv file
    df = pd.read_csv(file_path)
    yield df.to_dict(orient="records")

if __name__ == "__main__":
    print("Running covid19 data pipeline...")
    
    pipeline = dlt.pipeline(
        pipeline_name="covid19_cases_data_v4", <-- change this to ur preferred pipeline name
        destination="clickhouse",
        dataset_name="raw" 
    )

    load_info = pipeline.run(get_newdata_data())
    print(load_info)


    print("Covid 19 data pipeline finished successfully!")
```

3. Run the dlt pipeline from your terminal:
   ```
   docker compose --profile core up -d
   ```
   
   ```
   docker compose --profile jobs run --rm dlt python extract-loads/dlt-covid19-pipeline.py
   ```

## Step 3: Create dbt Models to Transform the Data
Now, you'll use dbt to clean this raw data and move it into a mart (or clean) schema.
Declare the new source: Tell dbt about the new raw table created by dlt. 
1.Create new sources.yml file inside dbt folder (dbt/transforms/newdbtfolder/sources.yml) and add the new source table.


├── dlt/
│   └──datasets/
│     └── newdata.csv  
├── dbt/
│   └──newdbt.yaml/
│     └── sources.yml  
├── clickhouse/
└── compose.yaml

```
# dbt/transforms/08_covid/sources.yml

version: 4

sources:
  - name: raw
    schema: raw
    tables:
      - name: raw___covid19_ez
        description: "Raw COVID-19 daily stats for ezi, loaded via dlt."

sources:
  - name: raw
    schema: raw
    tables:
      - name: raw___covid19_ez
        description: "Raw COVID-19 daily stats for ezi, loaded via dlt."

```

