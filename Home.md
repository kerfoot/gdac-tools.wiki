gdac-tools is a python toolbox for searching the U.S. IOOS Glider Data Assembly Center's (DAC) ERDDAP server for data sets submitted to the DAC by an international group of glider operators and data providers. The toolbox is built on top of the [erddapy package](https://ioos.github.io/erddapy/) and aims to simplify searches in order to identify glider data sets of interest. In addition to the information returned by [ERDDAP's Advanced Search](), such as start and end time and ERDDAP end points, search results also contain the following information:

1. **Glider name**
2. **WMO id**
3. **Approximate deployment location**
4. **Deployment track geographic bounding box**
5. **Number of profiles included in the data set**
6. **Number of days the data set covers**

The package consists of 2 classes: 

1. **GdacClient**: Provides the ability to search available glider data sets by geographic bounding box, time range, free text and variable names. Results of the searches contain detailed information (i.e.: last update time, number of profiles, duration, etc.) for each returned data set.  

2. **OsmcClieint**: Data sets returned from the search can then be used to search for the resulting profiles that are released to the [Global Telecommunication System](https://public.wmo.int/en/programmes/global-telecommunication-system), making the observations available for assimilation into ocean forecast models. These searches are performed via the [OsmcClient class](), which is included with this package. These searches are performed on the [Observing System Monitoring Center's ERDDAP server](https://osmc.noaa.gov/erddap/info/index.html), which provides a public store of all GTS observations.

This wiki provides detailed documentation on the toolbox contents and usage as well as a variety of additional functions that can be used to visualize the search results.

# Contents
+ [Installation](#installation)
+ [GdacClient Class](https://github.com/kerfoot/gdac-tools/wiki/API#gdacclient)
+ [Cookbook](https://github.com/kerfoot/gdac-tools/wiki/Cookbook)

# Installation

Conda:

    > git clone https://github.com/kerfoot/gdac-tools.git
    > cd ./gdutils
    > conda env create -f environment.yml

Since this toolbox is not (yet) a package installable via conda, pip, etc., you'll need to add this path to your PYTHONPATH in order import the package from within python.  While a bit tedious, this does provide the user with the ability to modify the source code and immediately see the changes. Conda provides [instructions on how to do this](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#saving-environment-variables).