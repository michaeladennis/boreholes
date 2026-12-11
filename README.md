# Boreholes and grassland productivity
![Kenyan rangeland cattle](images/kenya_livestock.jpg)

This repository contains an investiagtion on the relationship between boreholes and rangeland productivity. The blogpost can be found at this [link](https://michaeladennis.github.io/boreholes/reports/blog-post.html).

## Purpose
Kenyan rangelands are vital to regional ecosystems as well as local livelihoods (Soto et al. 2024). Livestock graze the grasslands in different herding patterns, often dictated by resource placement. A key part in this movement is water availability. Boreholes are large wells that provide fresh water to local communitities. Boreholes bring herders and livestock, potentially impacting grassland health (Liao et al., 2017). This analysis aims to assess the potential impact of boreholes on the relative productivity of surrounding grasslands. 


## Contents
This repository contains
- figures
- code to conduct analysis
- blog post

The structure is as follows:

```
├── R
│   └── boreholes.qmd
├── README.md
├── _quarto.yml
├── docs
│   ├── output
│   │   ├── rpi_vs_distance.png
│   │   └── rpi_vs_distance_norm.png
│   └── reports
│       ├── blog-post.html
│       ├── blog-post_files
│       └── kenya_livestock.jpg
├── images
│   ├── kenya_livestock.jpg
│   └── rangeland_kenya.webp
├── output
│   ├── boot_dist.png
│   ├── boot_log.png
│   ├── raw_dist.png
│   └── raw_log.png
└── reports
    ├── blog-post.html
    └── blog-post.qmd
```

The R folder contains the script necessary (`boreholes.qmd`) to perform the analysis including data transformations, model fits, and graph plots. The data folder is not tracked because of the size of the data. See the data section below for details regarding access. The docs folder and the `_quarto.yml` file contain the files to create a webpage in for the blog post. The images folder contains .png files used in the README and blog section. The output folder contains the graph outputs from the analysis. The reports folder contains a Quarto file that with the entire analysis and blog post, along with an html file to deploy the web page.


## Data
The data in this analysis can be accessed as follows:

- [Boreholes](https://www.mwater.co/)
- [RPI](https://www.sciencedirect.com/science/article/pii/S019005282600060X?fr=RR-2&ref=pdf_download&rr=a4d97cc49d3872d5)
- Kenya boundaries can be accessed through the [`rnaturalearth`](https://cran.r-project.org/web/packages/rnaturalearth/vignettes/rnaturalearth.html) package


## Authors and current contributors
[Michaela Dennis](https://github.com/michaeladennis).

### Acknowledgements

This analysis was completed as a part of the EDS 222 course taught by Max Czapanskiy and Sloane Stephenson.

## References 

1. Soto, G. E., Wilcox, S. W., Clark, P. E., Fava, F. P., Jensen, N. D., Kahiu, N., Liao, C., Porter, B., Sun, Y., & Barrett, C. B. (2024). Mapping rangeland health indicators in eastern Africa from 2000 to 2022. Earth System Science Data, 16(11), 5375–5404. https://doi.org/10.5194/essd-16-5375-2024
2. Liao, C., Clark, P. E., DeGloria, S. D., & Barrett, C. B. (2017). Complexity in the spatial utilization of rangelands: Pastoral mobility in the Horn of Africa. Applied Geography, 86, 208–219. https://doi.org/10.1016/j.apgeog.2017.07.003
3. Lomax, G. A., Powell, T. W. R., Lenton, T. M., & Cunliffe, A. M. (2026). The relative productivity index for assessing local impacts on rangeland condition: Refinement and evaluation. Rangelands, 48(4), 114–129. https://doi.org/10.1016/j.rala.2026.06.001
4. Barker, R. D., White, C. C., & Houston, J. F. T. (1992). Borehole siting in an African accelerated drought relief project. Geological Society, London, Special Publications, 66(1), 183–201. https://doi.org/10.1144/gsl.sp.1992.066.01.09
5. Ayoub, A. T. (1998). Extent, severity and causative factors of land degradation in the Sudan. Journal of Arid Environments, 38(3), 397–409. https://doi.org/10.1006/jare.1997.0346


### Data
1. Lomax, G., Powell, T., Lenton, T., & Cunliffe, A. M. (2026). Relative productivity index data for Kenya and northern Tanzania V2, 2000-2023. Zenodo. https://doi.org/10.5281/zenodo.21339812
2. mWater. (n.d.). mWater Portal. Retrieved December 8, 2026, from https://portal.mwater.co/
3. World map data from natural earth [R package rnaturalearth version 1.0.1]. (2023). R-Project.Org. https://doi.org/https://CRAN.R-project.org/package=rnaturalearth


### Images
1.  Guest User. (2023, March 23). NRT’s statement regarding the survival international report. Northern Rangelands Trust. https://www.nrt-kenya.org/news-2/2023/3/23/statement-regarding-the-survival-international-report
2.  Why Kenyan rangeland cattle need new methane emission factors. (2025). International Livestock Research Institute. https://www.ilri.org/news/why-kenyan-rangeland-cattle-need-new-methane-emission-factors
