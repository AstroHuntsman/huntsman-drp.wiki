The end-goal of `huntsman-drp` is to be fully automated. However, if you find that you need to do use the code for something that is not yet automated, this tutorial may help.

### Accessing files
`huntsman-drp` is designed to interface with a `mongodb` instance that contains the metadata (including the full file path) of every raw Huntsman exposure. Querying these files is done through a `RawDataTable` instance:
```
from huntsman.drp.datatable import RawDataTable

datatable = RawDataTable()
query_results = datatable.query()  # Returns a list of dictionaries
```
`RawDataTable` objects have a variety of functionality to filter query results. For example, to query a date range, you can do:
```
query_results = datatable.query(date_start="2020-01-10", date_end="2020-01-15", dataType="flat", filter="g_band")
```
To get a list of filenames that match your query, you can do:
```
filename_list = datatable.query_column("filename", **query_kwargs)
```

### Processing files
Processing collections of files is done via a `ButlerRepository` instance, which interfaces with the LSST stack.
```
from huntsman.drp.butler import ButlerRepository

repo = ButlerRepository("/path/to/repository")
```
Before you can use the butler repository, you must first ingest your files into the LSST stack:
```
repo.ingest_raw_files(filename_list)
```