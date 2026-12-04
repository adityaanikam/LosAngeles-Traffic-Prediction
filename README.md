# Los Angeles Traffic Data Analysis

An exploratory analysis of traffic location data from Los Angeles. It maps the locations, groups them by position, and flags unusual points. Despite the repository name, it does not train a model that predicts traffic.

## What the notebook does

- Cleans about 11,500 rows from `Traffic_Data.csv` (coordinates, traffic ID, intersection ID, and intersection name) with Pandas.
- Counts records per intersection and plots the intersections that appear most often.
- Groups locations with K-Means (5 clusters) and DBSCAN.
- Flags unusual points with Isolation Forest, with the contamination rate set to 1%.
- Draws scatter plots, density plots, and correlation heatmaps with Matplotlib and Seaborn.
- Builds interactive maps with Folium, including marker clusters and a heatmap.

## Files

| File | Contents |
| --- | --- |
| `file.ipynb` | The analysis notebook |
| `Traffic_Data.csv` | The traffic location data |
| `heatmap_traffic_map.html` | Interactive heatmap |
| `optimized_traffic_map.html` | Interactive map with clustered markers |

## View the maps

Download either HTML file and open it in a web browser. The clustered marker map is large and can be slow on older machines.

## Run the notebook

```
git clone https://github.com/adityaanikam/LosAngeles-Traffic-Prediction.git
cd LosAngeles-Traffic-Prediction
pip install pandas numpy matplotlib seaborn geopandas scikit-learn folium jupyter
jupyter notebook file.ipynb
```

## Limitations

- The notebook reads its inputs from a `traffic data/` folder, so `Traffic_Data.csv` has to be placed there first.
- Some cells use other files (collision records, traffic light shapes, and weather data) that are not included in this repository, so those cells will not run.
- The data has no timestamps or vehicle counts, so the counts show how often an intersection appears in the file, not how busy it is.
- The weather section assigns one placeholder date to every row, so it does not support any conclusion about weather and traffic.

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Contact

Maintainer: Aditya Nikam
Email: adityanikam033@gmail.com
