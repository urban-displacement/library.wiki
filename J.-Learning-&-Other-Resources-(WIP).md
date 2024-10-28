## R

* [Web scraping in R](https://www.scrapingdog.com/blog/web-scraping-r)
* [RStudio cheatsheets](https://www.rstudio.com/resources/cheatsheets/)
* [R shiny](https://docs.google.com/presentation/d/1IwEjtDLuDRzDpJlhmhZTeon9ERqq-WaCDZ83fqmO08Y/edit?ts=60e4c903#slide=id.p)
* [UChicago R spatial tutorials](https://spatialanalysis.github.io/tutorials/)
* [Urban Institute - R mapping and geospatial analysis guide](https://urbaninstitute.github.io/r-at-urban/mapping.html)
* [Spacial Social Networks](https://friendlycities-gatech.github.io/SSN_tutorial/)
* [Bivariate choropleth maps](https://cran.r-project.org/web/packages/biscale/vignettes/biscale.html)
* [OpenStreeMap data in R](https://github.com/ropensci/osmdata)

### Spatial analysis of Census data in R (`tigris`)
* [Slides](http://walker-data.com/umich-workshop/spatial-analysis/slides/#1)
* [Github repo](https://github.com/walkerke/umich-workshop)
* [video recording](http://ssdan.net/blog/webinar-resources-r-Mar2021)

### D-Lab workshops
* [R Fundamentals](https://github.com/dlab-berkeley/R-Fundamentals)
* [R Data Wrangling](https://github.com/dlab-berkeley/R-Data-Wrangling)
* [R Machine Learning](https://github.com/dlab-berkeley/R-Machine-Learning)
* [R Deep Learning](https://github.com/dlab-berkeley/R-Deep-Learning)

### US census data in R (`tidycensus`)
* [Basic usage of tidycensus](https://walker-data.com/tidycensus/articles/basic-usage.html)
* [Slides](http://walker-data.com/umich-workshop/census-data-in-r/slides/#1)
* [Github repo](https://github.com/walkerke/umich-workshop) (need [API key](https://api.census.gov/data/key_signup.html))
* [video recording](https://www.youtube.com/channel/UCCInmWMz0NVF9tA7-uCfUDg)
* Kyle Walker's [book](https://walker-data.com/census-r/index.html)
* [Load census variables](https://rdrr.io/cran/tidycensus/man/load_variables.html). For example, to look at 2019 5-year ACS variables:
```
vars <- load_variables(2019, "acs5")
View(vars)
```

### Canadian census data
* [Census Mapper](https://censusmapper.ca/)
* Documentation on `cancensus` R package [here](https://mountainmath.github.io/cancensus/) and [here](https://cran.r-project.org/web/packages/cancensus/vignettes/cancensus.html)

***

## Python

### Census data in Python
* [pygris package documentation](https://walker-data.com/pygris/)

### D-Lab workshops
* [Python Fundamentals](https://github.com/dlab-berkeley/Python-Fundamentals)
* [Python Data Wrangling](https://github.com/dlab-berkeley/Python-Data-Wrangling)
* [Python data visualization](https://github.com/dlab-berkeley/Python-Data-Visualization)
* [Python Machine Learning](https://github.com/dlab-berkeley/Python-Machine-Learning)
* [Python text analysis](https://github.com/dlab-berkeley/Python-Text-Analysis)
* [Python web scraping](https://github.com/dlab-berkeley/Python-Web-Scraping)
* [Python Web APIs](https://github.com/dlab-berkeley/Python-Web-APIs)
* Twitter text analysis in Python
   * [Part 1](https://dlab.berkeley.edu/news/twitter-text-analysis-friendly-introduction)
   * [Part 2](https://dlab.berkeley.edu/news/twitter-text-analysis-friendly-introduction-part-2)

### Spatial analysis in Python
* [Github](https://github.com/walkerke/umich-workshop-2023)
* [slides](https://walker-data.com/umich-workshop-2023/python/#1)
* [Spatial Data Science for Social Geography](https://martinfleischmann.net/sds/)
* [UW Geospatial Data Analysis Course](https://github.com/UW-GDA)

***

## Transit data
* [Transitland API](https://www.transit.land/feeds/f-drsb-wrta)
* [GTFS](https://transitfeeds.com/p/massdot/108)

## Urban Data Science
* [Urban Data Science course](https://urbandatascience.its.ucla.edu/) & [Github repo](https://github.com/UCLALuskin/urbandatascience/tree/main)

## Translating between Python and R  
* [Pandas (Python) functions and R equivalents](https://pandas.pydata.org/docs/getting_started/comparison/comparison_with_r.html)

## Geocoding
* [Esri geocoding](https://doc.arcgis.com/en/arcgis-online/reference/geocode.htm)
* [tidygeocoder (R)](https://cran.r-project.org/web/packages/tidygeocoder/vignettes/tidygeocoder.html)

## Google Earth Engine
* [Tutorial](https://developers.google.com/earth-engine/guides/getstarted)
* [Mapping Time-Series Satellite Images with Google Earth Engine API](https://dlab.berkeley.edu/news/mapping-time-series-satellite-images-google-earth-engine-api-1)

## QGIS
* [Jeff's School of Cities QGIS tutorial](https://schoolofcities.github.io/mapping-workshops-2023/qgis-intro)
* [Open Street Map download in QGIS](https://mdl.library.utoronto.ca/tutorials/exporting-map-data-osm-qgis)

## Git
* [git training](https://swcarpentry.github.io/git-novice/index.html)

## Visual Studio
* [Visual Studio tutorial videos](https://code.visualstudio.com/docs/getstarted/introvideos)

## Historical time series of Google Maps Street View
* [Zoetrope](https://zoetrope.pythonanywhere.com/)

## Unix
* [Unix training](https://swcarpentry.github.io/shell-novice/)

## Encrypting HTML webpages
* [staticrypt instructions](https://github.com/robinmoisson/staticrypt)

## Private Use Microdata Series (PUMS)
* Read [Chapter 9](https://walker-data.com/tidycensus/articles/pums-data.html)

## ArcGIS Online tutorial
* [D-lab slides](https://docs.google.com/presentation/d/17x_3WBIJ8fx6npfxAX_7pnb74GYRh9yt1gn6xxNwv4w/edit#slide=id.gbefa0dc4f8_0_33)

## ACS Microdata & International Census Data
* [resources/slides](http://ssdan.net/blog/webinar-resources-r-Mar2021)
* [slides](http://walker-data.com/umich-workshop/microdata/slides/#1)

## Census geographies
* [List of FIPS codes](https://transition.fcc.gov/oet/info/maps/census/fips/fips.txt#:~:text=FIPS%20codes%20are%20numbers%20which,to%20which%20the%20county%20belongs)
* [Understanding census GEOIDs](https://www.census.gov/programs-surveys/geography/guidance/geo-identifiers.html)

## ZTRAX data
* [presentation](https://docs.google.com/presentation/d/1Z-0oWe80K6tEQdlbWTExn05bvJtk7AS0juz3QTFhk9Q/edit?usp=sharing) (Patty Frontiera, D-Lab)
* [other presentation](https://drive.google.com/file/d/1_ECa2OvCIezYh5eTsrGJGrevif9e88NN/view) (Carl Boe, demography)

## Data visualization
* [Urban Institute guide for good data viz](https://urban-institute.medium.com/10-things-a-good-chart-communicates-a2245c0bef23)
* [Data viz decision tree](https://twitter.com/kdnuggets/status/1497194733998907438?s=27)
* [R color picker](https://learnui.design/tools/data-color-picker.html#divergent)
* [Color gradient generator](https://colordesigner.io/gradient-generator)
* [Color palette generator](http://vrl.cs.brown.edu/color)
* [Generate categorical color palettes](http://vrl.cs.brown.edu/color)
* [MoMa color palette](https://github.com/BlakeRMills/MoMAColors)
* [R color palettes](https://r-charts.com/color-palettes/)
* [Choosing colors in R](http://sthda.com/english/wiki/the-elements-of-choosing-colors-for-great-data-visualization-in-r)
* [Resources for choosing colors in R](https://www.datanovia.com/en/blog/r-colors-amazing-resources-you-want-to-know/)
* [Data visualization guide](https://data.europa.eu/apps/data-visualisation-guide/)


## Git
* branching & merging: [this](https://www.youtube.com/watch?v=QV0kVNvkMxc) & [this](https://www.youtube.com/watch?v=XX-Kct0PfFc)
* [removing data from commit history of repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)

# Regex
* [regex cheatsheet](https://cheatography.com/davechild/cheat-sheets/regular-expressions/)

## Berkeley statistical consulting
* https://statistics.berkeley.edu/consulting

## Bayesian Additive Regression Trees (BART)
* [bartMachine](https://arxiv.org/pdf/1312.2171.pdf)
* [BART - workflow for spatial data](https://geobrinkmann.com/post/bart-a-bayesian-machine-learning-workflow-for-complex-spatial-data/)

## SQL
* [W3 Schools Tutorial](https://www.w3schools.com/sql/default.asp)
* [University of Michigan - Coursera](https://www.coursera.org/learn/intro-sql/home/module/1)
* [IBM EdX](https://www.edx.org/course/sql-for-data-science)
* [String pattern matching](https://dev.mysql.com/doc/mysql-tutorial-excerpt/5.7/en/pattern-matching.html)