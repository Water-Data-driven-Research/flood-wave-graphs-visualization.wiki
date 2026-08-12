![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/3c63f62f-3a11-497e-a772-79e0d24fa21a)

# Description of classes

## Data preparation

The `GraphDataHandler` preprocesses the received data (a flood wave graph or a flood map), and saves it into a `GraphDataInterface` data class. The member variables of `GraphDataInterface` are the following:
* `graph_nodes`: a list of the nodes of the graph,
* `graph_edges`: a list of the edges of the graph,
* `min_date`: a datetime, the earliest date that the graph is visualized on,
* `stations`: the list of stations on the graph being mapped.

The `TimeSeriesDataHandler` preprocesses the received yearly or quarterly data (filters it according to a given year range), and saves it into a `TimeSeriesDataInterface` data class. The only member variable of `TimeSeriesDataInterface` is `statistics`, a dictionary which maps the station pairs to the data frames that contain statistics about them (flood wave count, flood wave propagation time, high water level flood wave count, high water level flood wave propagation time or slope error ratio).

## Plot data preparation

The `NodeDataCalculator` calculates the data required to plot the nodes of the graph and the data needed to create their hover text. It then saves these into a `NodeDataInterface`, to be used in calculating axis data, calculating edge data, and the plotting process itself. The member variables of `NodeDataInterface` are:
* `x_coordinates`: a list of the x-coordinates of the nodes,
* `y_coordinates`: a list of the y-coordinates of the nodes,
* `text_data`: a list of data to create hover texts.

The `AxisDataCalculator` calculates the data necessary to create the axes of the plot, then saves this data into an `AxisDataInterface` to be used in the plotting process. The member variables of `AxisDataInterface` are:
* `x_ticks`: a list of the ticks on the x-axis,
* `x_tick_labels`: a list of the labels of the ticks on the x-axis,
* `y_ticks`: a list of the ticks on the y-axis,
* `y_tick_labels`: a list of the labels of the ticks on the y-axis.

The `EdgeDataCalculator` calculates the data necessary to plot the edges of the graph and the data needed to create miniscule (invisible) markers in the middle of the edges that simulate hover text functionality. It then saves these into an `EdgeDataInterface` to be used in the plotting process. The member variables of `EdgeDataInterface` are:
* `directed_edge_data`: a list of the starting and ending positions of the directed edges on the graph (stored as dictionaries),
* `x_coordinates`: a list of the x-coordinates of the markers,
* `y_coordinates`: a list of the y-coordinates of the markers,
* `text_data`: a list of data to create hover texts.

## Plot creation

`GraphPlotter` creates the plot of the flood wave graph or flood map, then uses a method from the `GraphSaver` static class to save it as a static image.

`TimeSeriesDataPlotter` plots the received statistics, then uses a method from the `GraphSaver` static class to save it as a static image.

## Table creation

`DataTableCreator` creates and prints a pandas DataFrame containing information about station pairs over a period of time (total number of flood waves between them, their average propagation time and their average velocity), and saves it as a pickle file.