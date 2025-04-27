# Model
A model consists of a catchment and one or more time series. The model enforces a mass balance, inputs must equal outputs plus change in internal storage at all time points in the simulation. The catchment representation is semi-distributed which means that INCA/PERSiST lends itself well to so-called "embarrassingly parallel" solutions. Mass balances for all land cover types in a subcatchment can be solved in parallel ins a straight forward manner and it is theoretically possible to also solve subcatchments in parallel but the code will be more complex.
# Catchment
A catchment is the area of land from which incoming precipitation can flow into a surface water body such as a lake reservoir river or stream. A catchment consists of one or more subcatchments. Each catchment has an associated stream network which can be connected in a linear or branching manner. The terminus of the stream network is known as the catchment outlet
# Subcatchment
A subcatchment consists of one or more land cover types and a reach for transporting surface water. Water, sediment and solutes are routed from each land cover type in a subcatchment to the reach. Typically, subcatchments are defined as the area upstream of monitoring locations but may also be defined on the basis of, e.g., elevation or topography.
# Reach
A reach is the main stream channel within a subcatchment. A reach can have one or more inflowing upstream reaches but only a single outflow. Reaches receive inputs of water and potentially sediment and solutes from individual land cover types in their subcatchment as well as from upstream reaches.
# Land cover type
# Bucket
A bucket is the basic unit of processing within the model. A bucket contains water and may also hold solid material and solutes (e.g., nitrate, dissolved organic carbon, etc.). 