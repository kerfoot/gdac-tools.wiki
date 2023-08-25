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

The client connects to the IOOS Glider DAC ERDDAP server, fetches the allDatasets data set and stores the results in a pandas DataFrame:

    2023-08-21 22:46:23,184:__init__:INFO:Fetching allDatasets: https://gliders.ioos.us/erddap [line 373]
    2023-08-21 22:46:23,562:__init__:INFO:1663 datasets available [line 387]

And we can see the status of the client:

    > client
    <GdacClient(server='https://gliders.ioos.us/erddap', response_type='csv', num_datasets=0)>

**num_datasets** contains the number of data sets returned by a search and is currently 0 as there have been no searches performed. The **response_type** is _csv_ as this is the response format used internally by the client to parse results into a [pandas DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html?highlight=dataframe#pandas.DataFrame).

The list of available data sets, along with all of the ERDDAP parameters, can be accessed via client.erddap_datasets:

    > client.erddap_datasets.info()
    
    client.erddap_datasets.info()
    <class 'pandas.core.frame.DataFrame'>
    Index: 1667 entries, allDatasets to whoi_406-20160902T1700
    Data columns (total 35 columns):
     #   Column            Non-Null Count  Dtype
    ---  ------            --------------  -----
     0   accessible        1667 non-null   object
     1   institution       1667 non-null   object
     2   datastructure     1667 non-null   object
     3   cdm_data_type     1667 non-null   object
     4   class             1667 non-null   object
     5   title             1667 non-null   object
     6   minlongitude      1666 non-null   float64
     7   maxlongitude      1666 non-null   float64
     8   longitudespacing  0 non-null      float64
     9   minlatitude       1666 non-null   float64
     10  maxlatitude       1666 non-null   float64
     11  latitudespacing   0 non-null      float64
     12  minaltitude       1666 non-null   float64
     13  maxaltitude       1666 non-null   float64
     14  mintime           1665 non-null   datetime64[ns, UTC]
     15  maxtime           1666 non-null   datetime64[ns, UTC]
     16  timespacing       0 non-null      float64
     17  griddap           0 non-null      float64
     18  subset            1667 non-null   object
     19  tabledap          1667 non-null   object
     20  makeagraph        1667 non-null   object
     21  sos               0 non-null      float64
     22  wcs               0 non-null      float64
     23  wms               0 non-null      float64
     24  files             1666 non-null   object
     25  fgdc              1666 non-null   object
     26  iso19115          1666 non-null   object
     27  metadata          1667 non-null   object
     28  sourceurl         1667 non-null   object
     29  infourl           1667 non-null   object
     30  rss               1667 non-null   object
     31  email             1667 non-null   object
     32  testoutofdate     0 non-null      float64
     33  outofdate         0 non-null      float64
     34  summary           1667 non-null   object
    dtypes: datetime64[ns, UTC](2), float64(15), object(18)
    memory usage: 533.4+ KB

We are now ready to search for data sets of interest.

# Recent Dataset Search

# Geographic Search

# Time Constrained Search

# Format Search Results


