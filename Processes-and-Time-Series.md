# Solar Radiation
A time series of solar radiation is needed to estimate potential evaporation. Code to calculate solar radiation is available [here](https://github.com/INCAWQModels/Rewrite/blob/main/code/calculate_solar_radiation.py)
# Potential Evaporation
Potential evaporation can be calculated in a number of different ways. Currently, the code  which is available [here](https://github.com/INCAWQModels/Rewrite/blob/main/code/calculate_potential_evapotranspiration.py) calculates either Priestley-Taylor or Jensen-Haise McGuinness methods with user specifiable parameter values
# Actual Evaporation
# Soil Temperature
Soil temperature controls infiltration and biogeochemical processing rates. When the simulated soil temperature drops below a user-specified threshold for a bucket, it is assumed that water fluxes in and out of the bucket stop. Furthermore, all biogeochemical processing rates are soil temperature dependent. The soil temperature mode implemented [here](https://github.com/INCAWQModels/Rewrite/blob/main/code/calculate_soil_temperature.py) simulates soil temperature at a user-specified depth based on air temperature, insulation due to the snowpack (if present) and a soil thermal mass which can change depending on whether or not the sail is assumed to be frozen.
# Snow Dynamics