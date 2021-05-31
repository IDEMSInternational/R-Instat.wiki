# Setting up your R environment

1. Download the version of R currently bundled with R-Instat. This is currently [4.0.3](https://cran.r-project.org/bin/windows/base/R-4.0.3-win.exe) and can be [downloaded here](https://cran.r-project.org/bin/windows/base/R-4.0.3-win.exe). You can check `strRBundledVersion` in [clsRLink.vb](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/clsRLink.vb) to confirm this.

2. Install the R packages required for R-Instat. Do this in R or RStudio. The variable `pkgs` in [install_packages.R](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/static/InstatObject/R/install_packages.R) defines the list of required R package. Run the script below in R/RStudio to install all the required R packages.

``` r
pkgs <- c("reshape2", "lubridate","plyr", "dplyr", "rtf", "openxlsx", "ggplot2", "extRemes", "GGally", "agridat", "DAAG", "FactoMineR", "plotrix", "candisc", "R6", "openair", "circular", "survival", "Evapotranspiration", "clifro", "devtools", "factoextra", "circlize", "CircStats", "gridExtra", "ggfortify", "rio", "readxl", "lme4", "dummies", "ggthemes", "lazyeval", "stringr", "httr", "jsonlite", "fitdistrplus", "visreg", "climdex.pcic", "mosaic", "ncdf4", "getPass", "RMySQL", "DBI", "EnvStats", "signmedian.test", "sjPlot", "sjmisc", "plotly", "svglite", "htmlTable", "rje", "tidyr", "faraway", "ncdf.tools", "rrefine", "dae", "gapminder", "questionr", "nycflights13", "Lahman", "RcppRoll", "cmsaf", "sjlabelled", "maptools", "RColorBrewer", "colorRamps", "mapdata", "rworldmap", "rworldxtra", "e1071", "robustbase", "wakefield", "Hmisc", "SPEI", "agricolae", "sf", "weathermetrics", "geosphere", "ggmosaic", "readODS", "ggalt", "ggpmisc", "treemapify", "stringdist", "imputeTS", "chillR", "patchwork", "changepoint", "trend", "pbs", "visdat")

install.packages(pkgs)
```

3. After all the packages have installed close all instances of R/RStudio before running your development version of R-Instat.

## Note: Using multiple versions of R
If you need to use multiple versions of R, for example, when working on a branch or testing an older PR that still uses the the previous version of R, then you can force R-Instat to use a specific version of R. 

In `clsRLink.vb` in the function `StartREngine()` edit the line `REngine.SetEnvironmentVariables()`, currently [here](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/clsRLink.vb#L251) to:

`REngine.SetEnvironmentVariables("C:\Program Files\R\R-3.6.2\bin\i386", "C:\Program Files\R\R-3.6.2")`

where the two paths are the location of the version of R you wish to use in R-Instat. R-Instat will then run with this version of R instead of your most recently installed version referred to the registry. Remember to change this line this back before committing any changes or making a pull request.
# Translations
By default, the R-Instat user interface displays English language text. The Options dialog allows the user to change to a different language. Currently, the user can select English, French or Portuguese. This section describes how to maintain or improve the current translations. It also describes how to add a new language (e.g. Russian).

The R-Instat translation system consists of three main areas:
## The CrowdIn translation system
TODO

Resources:
- ISI produced translations of statistical terms into 31 languages ([link](https://www.isi-web.org/isi.cbs.nl/glossary/index.htm)). Please see issue #6504 for further details.
## Text positioning
Translated text may be longer than the original English text. This means that text is overwritten by (or overwrites) other user interface elements. Therefore, the user interface needs to be tested with the translations, and any positioning issues need to be resolved.
TODO
## Translation mechanism
This is the mechanism, used by all languages, that facilitates the switching and display of the different translations.
TODO