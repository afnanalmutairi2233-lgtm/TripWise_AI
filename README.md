# TripWise AI

**A notebook-based travel destination recommendation prototype**
An original collaborative project reconstructed from its Google Colab analysis.

> **Project status:** This repository preserves the supplied notebook and documents what it actually contains. It does not yet include a standalone application or dataset files. Notebook outputs are saved artifacts and have not been freshly reproduced in this repository.

## Project Overview

TripWise AI explores how destination attributes, hotel information, climate summaries, budget categories, and airport references can be combined to rank travel destinations against a manually specified preference profile. The original notebook demonstrates cosine similarity, nearest-neighbor search, K-Means clustering, and exploratory visualizations.

This is a descriptive and heuristic prototype. It has not been validated against traveler judgments or live travel availability.

## Problem Statement

Travelers may have several preferences when comparing destinations, including activities, budget, climate, trip duration, hotel rating, and region. The notebook explores a way to represent these preferences and compare them with destination records. It does not establish that recommendations are suitable for a particular traveler or current travel conditions.

## Project Objectives

- Integrate the destination, hotel, and airport datasets referenced in the original notebook.
- Engineer numeric and categorical features used by the notebook’s recommendation methods.
- Demonstrate similarity-based destination ranking and unsupervised destination grouping.
- Present exploratory views of destination coverage, hotel ratings, airport locations, temperatures, and destination attributes.
- Document the notebook’s saved results and methodological limitations without treating them as independently verified performance.

## Dataset Sources

The notebook references these datasets:

| Dataset | Reference in the notebook | Expected file |
|---|---|---|
| Worldwide travel cities, ratings, and climate | Kaggle: furkanima/worldwide-travel-cities-ratings-and-climate | Worldwide Travel Cities Dataset (Ratings and Climate).csv |
| TBO hotel records | Kaggle: raj713335/tbo-hotels-dataset | hotels.csv |
| Airports | Kaggle: divyanshrai/openflights-airports-database-2017; the notebook notes OpenFlights as the basis for its column names | airports.csv |

Dataset files are not included. The notebook uses KaggleHub to retrieve the referenced datasets at run time. The exact dataset snapshots, download dates, licenses, and redistribution permissions are not recorded in the notebook; verify those details with the dataset owners before using or redistributing data. See data/README.md for the expected files and access notes.

The notebook’s saved outputs report 560 rows and 19 columns for the city dataset. It reports 7,107 airport rows after filtering to airport records and keeping one row per city and country. The destination-to-hotel inner join reports 101,888 matched rows. These are saved notebook outputs, not results regenerated for this repository. The 101,888 rows are hotel-linked records, not unique destinations. A later export cell reports 316 destination rows.

## Data Integration and Preprocessing

The notebook:

1. Loads the city, hotel, and airport datasets.
2. Joins cities to hotels using city and country with an inner join. Cities without a matching hotel record are therefore excluded from that merged table.
3. Left-joins airport records on city and country. It filters airports to records whose type is airport, then keeps the first airport row for each city-country pair; this can omit additional airports for the same city.
4. Fills selected missing hotel text fields with “Not specified.” It fills missing airport numeric fields with -1 and selected airport text fields with “Unknown.”
5. Maps the hotel rating value “All” to an unknown value, records an unknown-rating indicator, then fills unknown encoded ratings using the median computed on the full merged dataset.

The saved missing-value output before text filling reports 42,092 missing attraction values, 4,123 description values, 4,606 hotel-facility values, 79 map values, and 2 address values among the merged hotel rows. The notebook later shows no remaining nulls in the inspected data after its filling and feature-engineering steps. These counts describe the saved notebook run only.

## Feature Engineering

The notebook creates or encodes:

- Nine destination-interest ratings: culture, adventure, nature, beaches, nightlife, cuisine, wellness, urban, and seclusion.
- Short-trip and one-week flags by searching the ideal-duration text.
- A yearly temperature feature by averaging the monthly values matched from a text field.
- An ordinal budget value: Budget = 1, Mid-range = 2, Luxury = 3.
- Hotel rating values from one to five, plus an indicator for records whose source rating was “All.”
- One-hot region columns.
- An airport-availability indicator.

**Known notebook limitation:** The temperature regular expression does not capture a leading minus sign. For example, the source preview shows a monthly average of -2.5, but the expression can parse its magnitude as positive 2.5. It also does not handle missing or malformed temperature strings robustly. The original notebook is preserved unchanged, so its derived temperature feature should not be treated as corrected.

The source does not document temperature units in the notebook. The preference example uses a temperature value of 22, but that alone does not establish the units.

## Recommendation Algorithms

### Cosine similarity

The notebook scales the 23 recommendation features using StandardScaler, scales a hard-coded preference profile with the same fitted scaler, then ranks city-level candidates by cosine similarity. The saved output’s top destination is Rijeka, Croatia, with a similarity score of 0.630534.

### Nearest Neighbors

The notebook fits scikit-learn NearestNeighbors with Euclidean distance on the same scaled feature space and retrieves the ten closest candidates to the hard-coded preference profile. This is a nearest-neighbor search, not a supervised KNN classifier.

### K-Means

The notebook fits K-Means to scaled destination features. It plots inertia for cluster counts from 2 to 10, then uses five clusters. The saved evaluation cell reports a silhouette score of 0.159. The notebook does not document a clear selection rule for five clusters; the saved score suggests clusters are not strongly separated.

## Recommendation Workflow

1. Load the three source datasets through the notebook’s KaggleHub cells.
2. Join and preprocess destination, hotel, and airport records.
3. Engineer and encode recommendation features.
4. Aggregate records into destination candidates.
5. Scale candidates and the example preference profile consistently.
6. Rank candidates independently with cosine similarity and nearest-neighbor distance.
7. Explore K-Means groupings and descriptive charts.

The original notebook uses a hard-coded example profile. It does not include an interactive preference form or a deployed application in this repository.

## Results and Evaluation

The following values are reported by saved notebook outputs and have not been freshly reproduced here:

| Notebook output | Saved value | How to interpret it |
|---|---:|---|
| K-Means silhouette score | 0.159 | Exploratory clustering summary; not evidence of useful traveler segments |
| Cosine Similarity “Precision@10” | 0.600 | Computed using an arbitrary cosine-similarity threshold of 0.50, not independent relevance labels |
| Intra-list diversity | 0.628 in the evaluation output | The following markdown instead says 0.372; this inconsistency is unresolved |
| Average top-10 nearest-neighbor distance | 4.853 | Distance in the notebook’s scaled feature space, not a quality score |
| Cosine / nearest-neighbor top-10 overlap | 7 of 10 (70%) | Agreement between two methods over the same feature representation, not independent validation |

The notebook’s “Precision@10” should not be read as validated precision: recommendations are called relevant based on their own similarity score, with no user relevance judgments. No train-validation-test evaluation or user study is present.

The saved cosine ranking begins with Rijeka (Croatia), Gdansk (Poland), Vilnius (Lithuania), Sintra (Portugal), and Dubrovnik (Croatia). These are saved notebook examples, not current travel recommendations.

## Exploratory Visualizations

The notebook creates:

- A destination-count choropleth by country.
- Hotel-rating counts by encoded budget category.
- A map of the retained airport records, colored by continent.
- Monthly average temperature lines for the ten countries with the most destination rows.
- A correlation heatmap for destination-interest ratings.

These charts describe the referenced dataset snapshots and the notebook’s transformations; they do not establish current conditions or causal relationships.

## Demonstration Screenshots

The following images were supplied by the project owner as screenshots from the demonstration. They are included without visual edits. The images show the brand name “Rafiqak”; the repository contains no web application source, and the notebook does not implement this interface. They should therefore be treated as visual references to the supplied demo, not as proof of runnable functionality in this repository.

The match percentages and airport details visible in the screenshots are screenshot-only values. They are not the notebook’s saved recommendation outputs and have not been reproduced here. The supplied images do not include screenshots of the notebook’s exploratory charts.

### Landing page and project context

![Arabic landing page shown in the supplied demo](images/landing-page-ar.png)

![Arabic project overview shown in the supplied demo](images/project-overview-ar.png)

![Arabic methodology section shown in the supplied demo](images/methodology-ar.png)

### Preference and planning screens

![Travel style preference sliders in the supplied demo](images/travel-style-preferences-en.png)

![Trip parameters shown in the supplied demo](images/trip-parameters-en.png)

![Planning feature summary shown in the supplied demo](images/planning-feature-summary-en.png)

### Destination recommendation screens

![Destination map popup shown in the supplied demo](images/destination-map-result-en.png)

![Destination recommendation cards shown in the supplied demo](images/recommendation-cards-en.png)

## Installation and Notebook Usage

The notebook was authored for Google Colab and uses KaggleHub to retrieve source datasets. Dataset access and Kaggle’s current access requirements may apply.

Create and activate a virtual environment:

    python -m venv .venv
    .venv\Scripts\Activate.ps1

On macOS or Linux, activate it with:

    source .venv/bin/activate

Install dependencies and open the notebook:

    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    jupyter notebook notebooks/TripWise_AI.ipynb

The saved notebook outputs show a Python 3.12 environment path, but no exact Python patch version is recorded. No local execution has been verified. A late notebook cell uses google.colab.files.download and is Colab-specific; that cell will not run unchanged in a standard local Jupyter environment.

## Limitations

- Source dataset snapshots, versions, licenses, and redistribution rights are not documented in the notebook.
- Dataset files are not included, and the complete pipeline has not been freshly run here.
- The exact unit of the temperature field is not established by the notebook.
- Temperature parsing mishandles negative values and lacks robust malformed/missing-value handling.
- The city-to-hotel inner join excludes destinations without a matching hotel.
- Airport deduplication retains only one airport per city-country pair.
- Hotel rating “All” values are median-imputed using the full merged dataset and flagged as unknown.
- Evaluation uses no independent traveler relevance labels or user study; reported metrics are exploratory heuristics.
- The diversity score differs between the saved evaluation output and the following narrative.
- The evaluation re-aggregates destinations by city name alone, unlike earlier cells that use both city and country. Same-named cities may be combined there.
- K-Means uses five clusters without a documented selection rationale.
- The notebook does not implement a Streamlit app, live availability, pricing, booking, or personalized user interface.

## Future Improvements

- Correct temperature parsing and add validation for negative, missing, and malformed values in a separately reviewed implementation.
- Use city and country consistently as the destination identity key.
- Measure join coverage and make airport selection policy explicit.
- Record dataset versions, retrieval dates, licenses, provenance, and measurement units.
- Replace threshold-based “Precision@10” with evaluation based on independently collected relevance judgments; keep heuristic diagnostics clearly labeled.
- Resolve the diversity-score discrepancy and document K-Means cluster selection.
- Add small, meaningful automated tests and verify the notebook in a reproducible environment with the required datasets.
- Add authentic, reviewed screenshots from the demonstration.
- Consider a separate application layer only after the notebook methodology and data access are reproducible.

## Acknowledgment

TripWise AI began as a group project. This portfolio repository preserves the original notebook and its context. Individual contributions beyond what is documented in the supplied materials are not inferred.
