Welcome to the MiamiHousingMLDataAnalysis wiki!
# Dataset Information

Dataset name: Miami Housing 2016

Dataset link: http://bit.ly/3VbwCaA

Publish date: June 16 2022

Author: Leo Grin

Data supplier: Steven C. Bourass.

The dataset can be acquired through OpenML or Kaggle website with the keyword “Miami Housing”.


# Dataset Description

The Data about the housing sale price of 13,932 single-family homes sold in Miami in 2016. The data type is scalar, it has 14 features and 13,932 instances (File size total: 1.63 MB)

There are 14 features including:

PARCELNO: unique identifier for each property. About 1% appear multiple times.

SALE_PRC: sale price ($)

LND_SQFOOT: land area (square feet)

TOT_LVG_AREA: floor area (square feet)

SPEC_FEAT_VAL: value of special features (e.g., swimming pools) ($)

RAIL_DIST: distance to the nearest rail line (an indicator of noise) (feet)

OCEAN_DIST: distance to the ocean (feet)

WATER_DIST: distance to the nearest body of water (feet)

CNTR_DIST: distance to the Miami central business district (feet)

SUBCNTR_DI: distance to the nearest subcenter (feet)

HWY_DIST: distance to the nearest highway (an indicator of noise) (feet)

age: age of the structure

avno60plus: dummy variable for airplane noise exceeding an acceptable level

structure_quality: quality of the structure

month_sold: sale month in 2016 (1 = Jan)

LATITUDE

LONGITUDE

The format of the dataset is ARFF datafile. The dataset doesn’t contain any empty values or errors. It was collected after 2016 and published on June 16, 2022. I tried running a few machine learning algorithms, and this data is quite useful because it can help users understand which aspects have the most effect on the price of housing in Miami. In my opinion, the dataset is quite out of date, however, it still can provide to users a more detailed look at the factors that affect home prices in Miami. Due to the fact that, people can remove or add these aspects to their requirement when looking for a house in Miami. Moreover, the analysis of this data will also provide a reference value on the given data.
# Data Visualization
![heatmap](https://user-images.githubusercontent.com/45856607/217986284-2aeee9ef-e455-41ec-941b-cf88276bbbda.png)
![correlation](https://user-images.githubusercontent.com/45856607/217986309-8a38b334-02dd-40c4-ab37-4f2cefb7d9f1.png)
![Correlation2](https://user-images.githubusercontent.com/45856607/217986364-33d8901f-4156-471b-a0f9-f9546f6a12d5.png)
