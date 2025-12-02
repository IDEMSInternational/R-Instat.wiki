# **Running R-Instat Functionality Inside RStudio**

**1\. Load Packages**

 R-Instat provides most of its back-end functionality through a set of R packages:

| `library(databook)` |
| :---- |

| `library(instatCalculations)` |
| :---- |

| `library(instatExtras)` |
| :---- |

| `library(instatClimatic)` |
| :---- |

**2\. Create a DataBook**

The **DataBook** class is the central object R-Instat uses to manage data, metadata, dialogs, and results.

| `data_book <- DataBook$new()` |
| :---- |

**3\. Import Data**

You can import any data frame or named list of data frames:

| `# Read data into R (here, from the datasets package) data("AirPassengers") # Add data into the data_book environment data_book$import_data(list(AirPassengers = AirPassengers))`  |
| :---- |

**4\. Access a Data Frame**

| `data_book$get_data_frame("AirPassengers")` |
| :---- |

This returns the stored data frame exactly as R-Instat would use it internally.

**5\. View Class Documentation**

To view documentation for the class:

| `?DataBook` |
| :---- |

This gives documentation on all the databook options.

# **R-Instat's Package Pages**
https://github.com/\[IDEMSInternational/databook\](https://github.com/IDEMSInternational/databook)

This is an R package containing assorted functions which are created for \[R-Instat\](https://r-instat.org/), a GUI-free front-end being developed for R. These functions are designed to provide standalone capabilities for various tasks within the R programming environment.

https://github.com/IDEMSInternational/instatCalculations

The instatCalculations package defines R6 classes and supporting functionality for the calculation system in R-Instat. It enables structured, modular, and reproducible workflows based on tidyverse-like logic but with full metadata integration and support for linked datasets. This package provides the core engine behind R-Instat’s flexible calculation framework. It allows for:

* Multi-step calculation pipelines
* Reusable and composable calculations
* Integration with metadata, grouping, and filters
* Support for linked datasets and summary workflows, which in turn encourages working with multilevel data.

https://github.com/IDEMSInternational/instatExtras/tree/main

This is an R package containing assorted functions which are created for \[R-Instat\](https://r-instat.org/), a GUI-free front-end being developed for R. These functions are designed to provide standalone capabilities for various tasks within the R programming environment.

