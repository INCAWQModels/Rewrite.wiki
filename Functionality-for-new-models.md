# Parameter Sets
The vision for the new version of INCA is that parameter sets will be stored as JSON files. A parameter set consists of a catchment description and a set of parameter values needed for routing water.
## Create new parameter set
Generate a new parameter set from a catchment description and a JSON parameter set precursor.
## Edit existing parameter set
## Retrieve a parameter set
Code to load a JSON format file into a Python dictionary object
## Save parameter set
Code to write out a Python dictionary to a JSON parameter file
# Data Management
Data management includes in memory, intermediate and long-term storage. As much as possible, in memory storage will use dictionary objects. There could be performance gains associated with moving to Pandas / numpy based storage but the use of these libraries would conflict with the design goal of using only routines from the Python standard library.
## In Memory
All tabular data will be stored as arrays and all structured data will be stored as dictionary objects
## Text Files
Intermediate storage will use text files. All text will be encoded in UTF-8
### .csv files
CSV files will be [RFC 4180](https://www.ietf.org/rfc/rfc4180.txt) compliant. Files are to consist of a single line of header text followed by one or more data rows.
### .json files
#### Metadata
#### Parameter schema
Parameter schemas will be JSON files that can be made compliant with the [JSON Schema](https://json-schema.org/)
#### Parameter set
#### Catchment description
## Database Storage