![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/0057e612-f41e-4996-a27d-015b60a28ab8)

# Description of classes

## Data preparation

The `GraphDataHandler` preprocesses the received data (a flood wave graph or a flood map), and saves it into a `GraphDataInterface` class. Its member variables are:
* `self.min_date`: a datetime, the earliest date that the graph is visualized on
* `self.pos`: a dictionary that maps the graph nodes to their eventual positions on the grid
* `self.stations`: the list of stations on the river

The `TimeSeriesDataHandler` preprocesses the received yearly and quarterly data, and saves it into a `TimeSeriesDataInterface` class. Its only member variable is `self.statistics`, a pandas DataFrame which includes the time series as well as the statistics (e.g. flood wave count, propagation time) to be visualized.

## Plot and table creation

`GraphPlotter` creates the plot of the flood wave graph or flood map, then uses a method from the `GraphSaver` static class to save it as a PDF file.

`TimeSeriesDataPlotter` plots the received statistics, then uses a method from the `GraphSaver` static class to save it as a PDF file.

`DataTableCreator` creates and prints a pandas DataFrame containing information about station pairs over a period of time (total number of flood waves between them, their average propagation time and their average velocity), and saves it as a pickle file.