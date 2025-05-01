# Parameter Sets
The vision for the new version of INCA is that parameter sets will be stored as JSON files. At a minimum, a parameter set consists of a catchment description and a set of parameter values needed for routing water.
## Create new parameter set
Generate a new parameter set from a catchment description and a JSON parameter set precursor. The catchment descriptor can be either an in memory dictionary or a [JSON file](https://github.com/INCAWQModels/Rewrite/blob/main/schemas/demoCatchmentStructure.json). The parameter set precursor is derived from a JSON schema but needs to be rewritten to take account of the number of catchment elements documented in the catchment structure. An example precursor file is available [here](https://github.com/INCAWQModels/Rewrite/blob/main/schemas/demoParameterSetPrecursor.json).

The code to generate a new parameter set is available [here](https://github.com/INCAWQModels/Rewrite/blob/main/code/parameter_generator.py)
## Edit existing parameter set.
A tkinter based UI will be available for interactive editing of a parameter set. The UI will be generated at run time based on a JSON parameter file.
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
A catchment description includes a series of objects to store names and abbreviations for buckets, land cover types, sub-catchments and reaches.
## Database Storage
The data stored as text files could also be stored in a database but the implementation details are outside the scope of the current project. The sqlite interface included in the Python standard could be used if data are stored using a relational model but the nested nature of the parameter set structure lends itself more readily to a NoSQL solution. 