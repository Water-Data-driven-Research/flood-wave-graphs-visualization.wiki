![implementation_diagram](https://app.diagrams.net/#G1SZW0fGmvKy0w8L69c2jPD8Cs3S25A6II#%7B%22pageId%22%3A%224KPaqgwMvBzjioL7OBmM%22%7D)

# Description of classes

## Data preparation

The `DataDownloaderBase` creates the data folder and contains the core data downloading functionality.

### Graph Data

The `GraphDataDownloader` downloads the flood wave graph or flood map (depending on which we want to visualize) from Google Drive as a pickle file.

Afterwards, the `GraphDataLoader` loads the downloaded flood wave graph.

Then, the `GraphDataHandler` preprocesses this data, and saves it into a `GraphDataInterface` class. Its only member variable is `self.graph`, which is the flood wave graph or flood map that is to be visualized.

### Time Series Data

The `TimeSeriesDataDownloader` downloads the statistics that are to be visualized from google drive as a dictionary from a pickle file.

Afterwards, the `TimeSeriesDataLoader` loads this downloaded data.

Then, the `TimeSeriesDataHandler` preprocesses this data, and saves it into a `TimeSeriesDataInterface` class. Its only member variable is `self.statistic`, which is the statistic (e.g. flood wave count, propagation time) to be visualized

## Plot creation