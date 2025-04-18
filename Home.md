# Goals
There are a number of goals for the rewrite. Most of them are inspired by earlier work with PERSIST and INCA as well as work done by NIVA on the MOBIUS framework. The plan is to rewrite INCA/PERSiST in Python for the reasons described below.
## Code Issues
### Open source
The code will be open source right from the beginning.
### Cross platform
The code will run on Windows, Linux and Mac platforms without modification
### Portable
As much as possible, the code will only use the Python standard libraries. For example, the user interface will be written in TKInter The only exception foreseen to this criteria is the need for a graphics library for displaying time series in the interactive version of the model
## Design Issues
### Modular
The UI code, model execution code and code to store or retrieve information will all be separate. This was one of the goals of the web-based INCA prototypes and supports the use of the model in interactive or batch mode.




# What to keep the same and what to change
## What to keep the same
### The existing conceptual structure works
The rewrite will keep the existing conceptual structure developed by Paul Whitehead and Dan Butterfield as much as possible, i.e., a model application is made up of one or more subcatchments, each of which drains to a reach. Subcatchments have one or more land cover types and all processing for a land cover type is done in a generic cell. Reaches can have one or more upstream reaches. Time series inputs can be specified at the land cover, subcatchment of landcover by subcatchment levels. 
### GUI and command line versions make sense
The rewrite will keep the current INCA design where a user can interact with the model either through a GUI or a command line interface. One of the selling points of INCA is that users can make changes to parameters and immediately see the effects. Combining this with separate command line versions gives a high level of flexibility for the different kinds of questions that can be answered.
## What to change
### More structured data and better metadata tracking
The rewrite will store all inputs and outputs as either JSON or CSV format text files. Parameter sets will be stored as nested JSON dictionaries, increasing their degree of readability. All input and output time series data will be stored in one CSV and JSON format file. All time series CSV files will have a datetime field in the first column, a location identifier in the second column and one or more data columns. The associated JSON file will store metadata about the time series data including provenance, creation date, etc.
### More PERSiST-like 
The main change in approach is make make the new INCA more like PERSiST. This will lead to three main differences between the current generation of INCA modes and where the rewrite is going. 
#### No longer necessary to calculate HER and SMD externally
One feature of the rewrite is that it will no longer be necessary to provide external time series of HER and SMD. These can be calculated in the model. This exists in a prototype version of INCA-N. It is still possible to give the model external SMD and HER inputs, but it is not necessary. 
#### Wider range of land cover representations
In the rewrite, a wider range of land cover representations will be possible as boxes could be assembled in an arbitrary manner. There are some unanswered design questions as to whether a box applies to a land cover type (e.g., the direct and soilwater boxes in INCA-N) or to a subcatchment (e.g., the groundwater box in INCA-N) but this should be relatively straight forward.
#### No more ODEs
The big difference in the rewritten version will be in the manner in which equations are solved. INCA uses systems of first order ODEs (Ordinary Differential Equations). PERSiST uses first difference equations. As far as I can tell, INCA and MOBIUS are unusual in their use of ODES. The other main models (HYPE and SWAT) use first difference equations. There are some pluses and minuses to moving away from ODES. The big pluses are that the coding is easier and it should be easier to develop new model variants. The big minus is that equations will no longer be solved simultaneously but in sequence. There is also a question of overshoots and undershoots. It should be possible to work around both these potential problems by setting an internal time step that is some small fraction of the external time step, e.g., an internal time step of 15 minutes for a daily time step model application would mean the internal time step was approximately 1% of the external time step. This would limit overshoot and undershoot and hopefully reduce the downside of sequential instead of simultaneous solutions as the actual changes in modelled series should be relatively small.
 
Using an internal time step would add some complexity to model code and would mean that models would run slower. I’m not sure that the latter is likely to be a real problem. For comparable catchment setups, PERSiST executes about 10X faster than INCA-C and 10X+ for INCA-P. One way to get around this would be to make some of the code run in parallel. Python supports code parallelization. My thought would be to set up subcatchments so all land cover types are run in parallel. The speed up in run time should be approximately 1/(# land cover types – 1). This would be the easy win as it would mean limited additional complexity in the code and a guaranteed improvement in model performance over serial execution. All in all, I suspect that a new model using an internal time step that is about 1% of the external time step would not be significantly slower than the current generation of INCA models which are restricted to running on a single core.
 
There are three other reasons to move away from ODES. First, they can blow up and it can take an inordinate amount of time to figure out why. First order equations could fail but should fail more gracefully as they don’t have the same sort of singularities as ODES. This should make running the model easier. Second, ODE solvers can deal with time varying inputs but typically don’t like it. The more the parameters in an equation change, the slower a solver will run as it will likely need to restart multiple times. Third, and probably most importantly, Dan’s wrappers for ODE solvers are bespoke. They are extremely sophisticated, very terse and finely tuned. The more I look at them, the more I am in awe of what he managed to accomplish.

