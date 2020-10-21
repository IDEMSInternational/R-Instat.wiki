# Information for developers

## Setting up your R environment

1. Download the version of R currently bundled with R-Instat. This is currently [4.0.3](https://cran.r-project.org/bin/windows/base/R-4.0.3-win.exe) and can be [downloaded here](https://cran.r-project.org/bin/windows/base/R-4.0.3-win.exe). You can check `strRBundledVersion` in [clsRLink.vb](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/clsRLink.vb) to confirm this.

2. Install the R packages required in R-Instat. The variable `pkgs` in [install_packages.R](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/static/InstatObject/R/install_packages.R) defines the list of required R package. Use the script below to install all the required R packages.

``` r
pkgs <- c("reshape2", "lubridate","plyr", "dplyr", "rtf", "openxlsx", "ggplot2", "extRemes", "GGally", "agridat", "DAAG", "FactoMineR", "plotrix", "candisc", "R6", "openair", "circular", "survival", "Evapotranspiration", "clifro", "devtools", "factoextra", "circlize", "CircStats", "gridExtra", "ggfortify", "rio", "readxl", "lme4", "dummies", "ggthemes", "lazyeval", "stringr", "httr", "jsonlite", "fitdistrplus", "visreg", "climdex.pcic", "mosaic", "ncdf4", "getPass", "RMySQL", "DBI", "EnvStats", "signmedian.test", "sjPlot", "sjmisc", "plotly", "svglite", "htmlTable", "rje", "tidyr", "faraway", "ncdf.tools", "rrefine", "dae", "gapminder", "questionr", "nycflights13", "Lahman", "RcppRoll", "cmsaf", "sjlabelled", "maptools", "RColorBrewer", "colorRamps", "mapdata", "rworldmap", "rworldxtra", "e1071", "robustbase", "wakefield", "Hmisc", "SPEI", "agricolae", "sf", "weathermetrics", "geosphere", "ggmosaic", "readODS", "ggalt", "ggpmisc", "treemapify", "stringdist", "imputeTS", "chillR", "patchwork", "changepoint", "trend", "pbs", "visdat")

install.packages(pkgs)
```

3. After all the packages have installed close all instances of R/RStudio before running your development version of R-Instat.