# Setting up your R environment

1. Download the version of R currently bundled with R-Instat. You can check the value of `strRBundledVersion` in [clsRLink.vb](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/clsRLink.vb) to find the current version. Download R from CRAN https://cran.r-project.org/bin/windows/base/

2. Install the R packages required for R-Instat. Do this in R or RStudio. The variable `pkgs` in [install_packages.R](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/static/InstatObject/R/install_packages.R) defines the list of required R package. Run the line that start `pkgs <-` to define the list of packages and then run the following line to install all the packages.
``` r
install.packages(pkgs)
```

Also install the `mmtable2` package, which needs to be installed separately as it is not currently available on CRAN:

``` r
devtools::install_github("ianmoran11/mmtable2")
```

3. After all the packages have installed close all instances of R/RStudio before running your development version of R-Instat.

## Note: Using multiple versions of R
If you need to use multiple versions of R, for example, when working on a branch or testing an older PR that still uses the the previous version of R, then you can force R-Instat to use a specific version of R. 

In `clsRLink.vb` in the function `StartREngine()` edit the line `REngine.SetEnvironmentVariables()`, currently [here](https://github.com/africanmathsinitiative/R-Instat/blob/master/instat/clsRLink.vb#L251) to:

`REngine.SetEnvironmentVariables("C:\Program Files\R\R-3.6.2\bin\i386", "C:\Program Files\R\R-3.6.2")`

where the two paths are the location of the version of R you wish to use in R-Instat. R-Instat will then run with this version of R instead of your most recently installed version referred to the registry. Remember to change this line this back before committing any changes or making a pull request.

# Adding a new R package to R-Instat
## When to add a new R package
Adding a new R package requirement to R-Instat means users will have access to the functionalities of that package when they install R-Instat. However, it means increasing the size of the R-Instat installation, which can be significant depending on: the size of the package, the size of example data included, the number and size of dependencies of that package (which will also be included).

Generally an R package should be added when:
- A dialog needs to use a function from the package
- The package includes particularly interesting or useful example data sets which we would like users to have access to e.g. students or to be able to mention in an R-Instat tutorial document/video

In some rare cases we may wish to include an R package which satisfies neither of these but would be useful for users to have access to e.g. in the script window or in a half-way dialog where the package is not already explicitly mentioned. However, this should be done with caution and consider the benefits of adding this package for a potentially limited use case vs the increased installation size and dependencies created for all users. Note that users can also install their own R packages (with online access) from within R-Instat. Hence it may not be necessary to include the package as a dependency if the use case is small and the potential users will be able to install the R package themselves.

## How to add a new R package
To include a new R package add the package name to the file `instat/static/InstatObject/R/r_packages.json` add a new element.

``` 
   {
      "name": "[name of package]",
      "installed_from": "[location installed from i.e. CRAN, GitHub]",
      "type": "[type of install]",
      "priority": [order when installed],
      "install_dependencies": [true/false],
      "force": [true/defaults to false if not included]
    }
```
### Examples
**Install from CRAN**
``` 
   {
      "name": "[name of package]",
      "installed_from": "https://cloud.r-project.org",
      "type": "win.binary",
      "priority": 30,
      "install_dependencies": true
    }
```
* Set priority as 30, as all CRAN packages get installed together. 
* Set install_dependencies as true to make sure packages is installed correctly.
**Install from CRAN archive**
``` 
   {
      "name": "[name of package]",
      "installed_from": "https://cran.r-project.org/src/contrib/Archive/[package URL .tar.gz]",
      "type": "source",
      "priority": [40?],
      "install_dependencies": [true/false]
    }
```
* Set installed_from as the URL of the package source from CRAN archive.
* Set priority as below or above 30 depending on which packages need to be installed first.
**Install from GitHub**
``` 
   {
      "name": "[name of package]",
      "installed_from": "[Github repo]",
      "type": "github",
      "priority": [priority],
      "install_dependencies": [true/false]
      "force": [true/false]
    }
```
* Set installed_from as the Github repo. i.e. "IDEMSInternational/databook".
* Set priority as below or above 30 depending on which packages need to be installed first.


# Translations
By default, the R-Instat user interface displays English language text. The Options dialog allows the user to change to a different language. Currently, the user can select English, French or Portuguese. This section describes how to maintain or improve the current translations. It also describes how to add a new language (e.g. Russian).

The R-Instat translation system consists of three main areas:
## The CrowdIn translation system
Please see [Translating R-Instat](https://github.com/africanmathsinitiative/R-Instat/wiki/Translating-R-Instat) for further details.
## Text positioning
Translated text may be longer than the original English text. This means that text is overwritten by (or overwrites) other user interface elements. Therefore, the user interface needs to be tested with the translations, and any positioning issues need to be resolved.
TODO
## Translation mechanism
This is the mechanism, used by all languages, that facilitates the switching and display of the different translations.
TODO