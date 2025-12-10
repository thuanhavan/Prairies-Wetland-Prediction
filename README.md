# Prairies-Wetland-Prediction
A workflow for wetland mapping using survey data from DUCKS.


A complete workflow for modeling and predicting wetland soils across the Canadian Prairies using survey data from Ducks Unlimited Canada (DUC) and multi-source geospatial predictors. This repository standardizes wetland sample integration, feature extraction, and machine-learning–based spatial prediction over Prairie croplands.


🌾 Project Overview
Wetlands play a critical ecological role in the Prairie region—supporting biodiversity, improving water quality, and influencing hydrological processes. This project builds a reproducible workflow to:
Use wetland survey data from Ducks Unlimited
Extract environmental, spectral, climatic, and topographic features
Train a machine-learning model (RF/XGBoost)
Predict wetland soil presence across Prairie croplands
Generate probability maps and binary wetland masks
This workflow supports large-scale wetland mapping, soil–water modeling, habitat monitoring, and environmental decision-support systems.


🗂️ Data Sources
1. Ducks Unlimited Canada (DUC) Wetland Survey Data
Ground-truth wetland points/polygons
Used as the reference labels (wetland / non-wetland)

2. Satellite & Remote Sensing Predictors
Sentinel-1 (VV, VH) backscatter
Sentinel-2 (optical bands + indices): NDVI, NDWI, EVI, RE bands
Landsat & HLS (optional)

3. Climate & Hydrological Predictors
ERA5 climate (temperature, precipitation)
Soil moisture products (if available)

4. Topographic Predictors
SRTM DEM
Slope, aspect, TWI, curvature

5. Land Cover / Crop Mask
Crop mask of Prairie croplands
Used to restrict prediction to agricultural land

<img width="1244" height="776" alt="image" src="https://github.com/user-attachments/assets/98ecaabc-e246-4bda-93c0-2a42b4ce8b37" />






🔧 Workflow Summary
Import wetland survey data (DUC)
Prepare non-wetland samples using crop mask or random sampling
Extract predictors from multiple data sources
Build training dataset (wetland vs non-wetland)
Train a machine-learning model (Random Forest/XGBoost)
Predict wetland probability across Prairie croplands

🌍 Applications
Prairie wetland inventory & monitoring
Soil–water modeling
Agricultural drainage risk analysis
Habitat mapping
Environmental planning and conservation
Integration into crop modeling workflows



📬 Contact
Thuan Ha
thuan.ha@usask.ca
Research Officer, University of Saskatchewan
GitHub: https://github.com/thuanhavan
Generate final wetland mask using probability threshold
Export maps and statistics
