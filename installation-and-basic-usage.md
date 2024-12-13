## Installation

To install airbite, use pip:
`pip install airbite`


## Basic Usage


There are a total of 5 steps you need to perform for moving data between sources and destiantions (after `import airbite`):

1. Create source config
2. Create source
3. Create destination config (optional)
4. Create destination (optional)
5. Write data into destination:
    - `destination.write(source, ...)`
6. (Optional) You can also just read the data from the source for exploration:
    - `source.read_to_pandas(...)`
    - `source.read_to_iterator(...)`

## Basic example

```py

import airbite

# step #1
s_config = airbite.SourceFileConfig(    
    dataset_name="data_a",
    format="csv",
    provider=SourceFile.LocalFilesystemLimited(storage="local"), 
    url="./data/a.csv",
)
# step #2
source = airbite.create_source(s_config)
# step #3
d_config = airbite.DestinationDuckDBConfig(db_path=".cache/my_cache")
# step #4
destination = airbite.create_destination(d_config)
# step #5
airbite.destination.write(source=source, streams= '*')

```

