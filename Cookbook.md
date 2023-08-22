> [Wiki](https://github.com/kerfoot/gdac-tools/wiki) ▸ **Cookbook**

A collection of examples intended to demonstrate the use of [gdac-tools](https://github.com/kerfoot/gdac-tools). These examples, as as well as others, can be found in the [examples folder](https://github.com/kerfoot/gdac-tools/tree/main/examples).

# Contents
+ [Create a GdacClient Instance](#instantiation)
+ [Search for Recently Updated Data Sets](#recent-dataset-search)
+ [Geographic Search](#geographic-search)
+ [Time Constrained Search](#time-constrained-search)
+ [Search Result Formatting](#format-search-results)

# Instantiation

Searches are performed via the [GdacClient]() class, which must be created to connect to the [IOOS Glider Data Assembly Center ERDDAP server](https://gliders.ioos.us/erddap/info/index.html?page=1&itemsPerPage=1000). An instance is created as follows:

    > from gdt.erddap import GdacClient
    > import logging

    > # Set up logger
    > log_level = getattr(logging, 'INFO')
    > log_format = '%(asctime)s:%(module)s:%(levelname)s:%(message)s [line %(lineno)d]'
    > logging.basicConfig(format=log_format, level=log_level)
    
    > client = GdacClient()

On successful connection to the ERDDAP server, the number of available data sets is displayed:

    2023-08-21 22:46:23,184:__init__:INFO:Fetching allDatasets: https://gliders.ioos.us/erddap [line 373]
    2023-08-21 22:46:23,562:__init__:INFO:1663 datasets available [line 387]

And we can see the status of the client:

    > client
    <GdacClient(server='https://gliders.ioos.us/erddap', response_type='csv', num_datasets=0)>

The **num_datasets** is currently 0 as there have been no searches performed yet. The **response_type** is _csv_ as this is the response format used internally by the client to parse results into a [pandas DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html?highlight=dataframe#pandas.DataFrame).

We are now ready to search for data sets of interest.

# Recent Dataset Search

# Geographic Search

# Time Constrained Search

# Format Search Results


