# Dataset setup

No dataset files are included in this repository. The original notebook references these Kaggle datasets and expected filenames:

1. furkanima/worldwide-travel-cities-ratings-and-climate
   Expected file: Worldwide Travel Cities Dataset (Ratings and Climate).csv
2. raj713335/tbo-hotels-dataset
   Expected file: hotels.csv
3. divyanshrai/openflights-airports-database-2017
   Expected file: airports.csv

The notebook downloads datasets with KaggleHub using these dataset identifiers. It expects access to the corresponding dataset files in the paths returned by KaggleHub.

The notebook’s airport column names are assigned manually based on the OpenFlights Airports Database format. Verify that the downloaded file structure still matches the notebook before running it.

Dataset snapshots, retrieval dates, licenses, and redistribution permissions are not recorded in the supplied notebook. Obtain datasets directly from their referenced sources and review the owners’ current terms. Do not commit downloaded data to this repository.
