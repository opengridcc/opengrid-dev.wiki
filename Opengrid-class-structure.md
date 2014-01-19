Opengrid consists of several classes and software packages. I propose to use this page as a general overview of the intended functionality of these components and the interactions between the components.

# Dassling

# Python Classes
## Library
found in root/library
### Fluksoapi.py
This module (?) allows to pull data from the fluxo servers.
### houseprint.py
This module contains functions for fetching (all) sensor data / metadata from a google spreadsheet using gspread.
### storetimeseriesdata.py
This module stores timeseries data. For each sensor a separate datafile and metafile are created. This module also provides functions for fetching data from the stored files. Usage:
tsd= TimeSeriesData(sensorid)
tsd.getAllData() -> returns a dictionary with two lists: one list containing timestamps and one list containing the measurements (stored as floats).

## Scripts
todo

# Dasling 