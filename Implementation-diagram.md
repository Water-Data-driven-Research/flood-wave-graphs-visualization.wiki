![Flood Wave Graph Visualization implementation diagram](https://github.com/user-attachments/assets/eab6009e-59ae-41f7-bbbc-8e6549801c13)

# Description of classes

## Data preparation

The `DataDownloaderBase` creates the data folder and contains the core data downloading functionality.

### Graph Data

The `GraphDataDownloader` downloads the flood wave graph or flood map (depending on which we want to visualize) from Google Drive as a pickle file.

Afterwards, the `GraphDataLoader` loads the downloaded flood wave graph.

Then, the `GraphDataHandler` preprocesses this data, and saves it into a `GraphDataInterface` class. Its member variables are:
* `self.min_date`: a datetime, the earliest date that the graph is visualized on
* `self.pos`: a dictionary that maps the graph nodes to their eventual positions on the grid
* `self.stations`: the list of stations on the river

### Time Series Data

The `TimeSeriesDataDownloader` downloads the statistics that are to be visualized from Google Drive as a pickle file.

Afterwards, the `TimeSeriesDataLoader` loads this downloaded data.

Then, the `TimeSeriesDataHandler` preprocesses this data, and saves it into a `TimeSeriesDataInterface` class. Its only member variable is `self.statistics`, a pandas DataFrame which includes the time series as well as the statistics (e.g. flood wave count, propagation time) to be visualized.

## Plot creation

`GraphVisualizer` instantiates `GraphPlotter`, which in turn creates the plot of the flood wave graph or flood map, then uses a method from the `GraphSaver` static class to save it as a PDF file.

`TimeSeriesDataVisualizer` instantiates `TimeSeriesDataPlotter`, which in turn plots the received statistics, then uses a method from the `GraphSaver` static class to save it as a PDF file.