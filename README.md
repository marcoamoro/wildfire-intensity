# Wildfire Intensity in the Northwest Territories, Canada

A WIP exploratory analysis of NASA wildfire data from the Northwest Territories (NWT), Canada, asking whether topographical and environmental factors can explain wildfire intensity and the amount of carbon released.

## Main questions

- Which factors (soil moisture, elevation, stand age, etc.) are related to burn depth, which is use as a measure of fire intensity?
- Is there a relationship between burn depth and the amount of carbon combusted?
- Do the fires show any geographic clustering patterns when mapped

## Data

Three CSV files from https://www.earthdata.nasa.gov/data/catalog/ornl-cloud-above-soil-radiocarbon-nwt-1664-1#overview:

| File | Contents |
|---|---|
| `Radiocarbon_site_data.csv` | 32 burned plots: location, elevation, moisture class, stand age, burn depth, carbon pools |
| `NWT_Young_Burned_Area.csv` | Burned area by year of burn |
| `Soil_radiocarbon_data.csv` | 105 soil samples with radiocarbon measurements |


## Running the notebook

```bash
pip install numpy pandas matplotlib statsmodels jupyter
jupyter notebook wildfires_eda_cleaned.ipynb
```

## Author

Marco Amoro, 
@marcoamoro
