![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/7578e18d-2525-463f-b3dd-82655ad96529)

# Description of classes

## Data preparation

The `GraphDataHandler` preprocesses the received data (a flood wave graph or a flood map), and saves it into a `GraphDataInterface` data class. The member variables of `GraphDataInterface` are the following:
* `min_date`: a datetime, the earliest date that the graph is visualized on
* `stations`: the list of stations on the graph being mapped
* `pos`: a dictionary that maps the graph nodes to their eventual positions on the grid

The `TimeSeriesDataHandler` preprocesses the received yearly and quarterly data, and saves it into a `TimeSeriesDataInterface` data class. The only member variable of `TimeSeriesDataInterface` is `statistics`, a pandas DataFrame which includes the time series as well as the statistics (e.g. flood wave count, propagation time) to be visualized.

## Plot creation

`GraphPlotter` creates the plot of the flood wave graph or flood map, then uses a method from the `GraphSaver` static class to save it as a static image.

`TimeSeriesDataPlotter` plots the received statistics, then uses a method from the `GraphSaver` static class to save it as a static image.

## Table creation

`DataTableCreator` creates and prints a pandas DataFrame containing information about station pairs over a period of time (total number of flood waves between them, their average propagation time and their average velocity), and saves it as a pickle file.