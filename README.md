# Sidewalk Clustering - Beirut Urban Research

This notebook documents a K-Means clustering pipeline I built as part of an urban 
research project at the **American University of Beirut (AUB)**, studying pedestrian 
infrastructure across Beirut's street network.

The original analysis was done on a real GIS dataset of -14,000 sidewalk segments. 
This version uses **synthetic data only**.

---

## What this does

Takes a set of sidewalk segment attributes (width, obstacles, greenery, street type, etc.) 
and groups them into typologies using K-Means clustering — without any predefined labels. 
The goal was to let patterns in the data surface naturally.

Steps covered:
- Generating synthetic sidewalk data with realistic feature distributions
- Encoding categorical variables and normalizing features
- Selecting k using the Elbow Method + Silhouette Score
- Running final clustering at k=6
- Profiling and visualizing the resulting clusters

---

## Files

`sidewalk_clustering_demo.ipynb` : Main notebook - fully executed with outputs
`requirements.txt` : Dependencies

---

## Stack

Python · pandas · scikit-learn · matplotlib

---

## Run it yourself


```bash
pip install -r requirements.txt
jupyter lab sidewalk_clustering_demo.ipynb
```

