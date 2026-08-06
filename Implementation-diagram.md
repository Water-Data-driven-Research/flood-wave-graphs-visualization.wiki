![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/b43414a4-db9b-4bb3-8383-86b5b6b435ae)

# Description of classes

## Data preparation

The `GraphDataHandler` preprocesses the received data (a flood wave graph or a flood map), and saves it into a `GraphDataInterface` data class. The member variables of `GraphDataInterface` are the following:
* `min_date`: a datetime, the earliest date that the graph is visualized on
* `stations`: the list of stations on the graph being mapped
* `pos`: a dictionary that maps the graph nodes to their eventual positions on the grid

The `TimeSeriesDataHandler` preprocesses the received yearly or quarterly data (filters it according to a given year range), and saves it into a `TimeSeriesDataInterface` data class. The only member variable of `TimeSeriesDataInterface` is `statistics`, a dictionary which maps the station pairs to the data frames that contain statistics about them (flood wave count, flood wave propagation time, high water level flood wave count, high water level flood wave propagation time or slope error ratio).

## Plot creation

`GraphPlotter` creates the plot of the flood wave graph or flood map, then uses a method from the `GraphSaver` static class to save it as a static image.

`TimeSeriesDataPlotter` plots the received statistics, then uses a method from the `GraphSaver` static class to save it as a static image.

## Table creation

`DataTableCreator` creates and prints a pandas DataFrame containing information about station pairs over a period of time (total number of flood waves between them, their average propagation time and their average velocity), and saves it as a pickle file.