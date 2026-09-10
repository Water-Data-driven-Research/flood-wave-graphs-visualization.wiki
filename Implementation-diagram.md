![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/9c606958-0699-43f6-83eb-274849f714c8)
# Description of classes

## Data preparation

The `GraphDataHandler` preprocesses the received data (a flood wave graph or a flood map), and saves it into a `GraphDataInterface` data class. The member variables of `GraphDataInterface` are the following:
* `graph_nodes`: a list of the nodes of the graph,
* `graph_edges`: a list of the edges of the graph,
* `min_date`: a datetime, the earliest date that the graph is visualized on,
* `stations`: the list of stations on the graph being mapped,
* `pos`: a dictionary that maps the graph nodes to their eventual positions on the grid.

The `TimeSeriesDataHandler` preprocesses the received yearly or quarterly data (filters it according to a given year range), and saves it into a `TimeSeriesDataInterface` data class. The only member variable of `TimeSeriesDataInterface` is `statistics`, a dictionary which maps the station pairs to the data frames that contain statistics about them (flood wave count, flood wave propagation time, high water level flood wave count, high water level flood wave propagation time or slope error ratio).

## Plot data preparation

The `NodeDataCalculator` calculates the data required to plot the nodes of the graph and the data needed to create their hover text. It then saves these into a `NodeDataInterface` to be used in the plotting process. The member variables of `NodeDataInterface` are:
* `x_coordinates`: a list of the x-coordinates of the nodes,
* `y_coordinates`: a list of the y-coordinates of the nodes,
* `level_differences` a list of the water level differences between the delta peaks (nodes) and the level groups of the stations,
* `text_data`: a list of data to create hover texts.

The `AxisDataCalculator` calculates the data necessary to create the axes of the plot, then saves this data into an `AxisDataInterface` to be used in the plotting process. The member variables of `AxisDataInterface` are:
* `x_ticks`: a list of the ticks on the x-axis,
* `x_tick_labels`: a list of the labels of the ticks on the x-axis,
* `y_ticks`: a list of the ticks on the y-axis,
* `y_tick_labels`: a list of the labels of the ticks on the y-axis.

The `EdgeDataCalculator` calculates the data necessary to plot the edges of the graph. It then saves these into an `EdgeDataInterface` to be used in the plotting process. The only member variable of `EdgeDataInterface` is:
* `directed_edge_data`: a list of the starting and ending positions of the directed edges on the graph (stored as dictionaries).

## Plot creation

`FWGDataCreator` instantiates a `NodeDataCalculator`, and `AxisDataCalculator`, and an `EdgeDataCalculator` with its `GraphDataInterface`, and then saves the `NodeDataInterface`, the `AxisDataInterface`, and the `EdgeDataInterface` into member variables.

`FWGPlotter` creates the plot of the flood wave graph using the member variables of a `FWGDataCreator`.

`FloodMapPlotter` is a wrapper class that adds a `get_flood_map_plot()` method to FWGPlotter, which adds extra red lines to the boundary stations of the flood map.

`TimeSeriesDataPlotter` plots the received statistics.

`DeltaPeakDataHandler` preprocesses the received data (time series data on water levels, on delta peaks, the null point of the station), and saves it into a `DeltaPeakDataInterface` data class. The member variables of `DeltaPeakDataInterface` are the following:
* `delta_peaks`: a pandas series of the delta peak water levels,
* `data_points`: a pandas series of the water level data,
* `delta`: an integer, the delta value we are currently using.

`PlotSaver` is a static class that includes a method to save plots using the `write_image()` method in `plotly`.

`DeltaPeakPlotter` plots the received time series data of water levels and delta peaks.

## Table creation

`DataTableCreator` creates and prints a pandas DataFrame containing information about station pairs over a period of time (total number of flood waves between them, their average propagation time and their average velocity), and saves it as a pickle file.