<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-264bad14-7fff-fe3c-3a4d-3ea026161422"><h1 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:20pt;margin-bottom:0pt;padding:0pt 0pt 6pt 0pt;"><span style="font-size:20pt;font-family:'IBM Plex Sans',sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Running R-Instat Functionality Inside RStudio</span></h1><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:6pt 0pt 12pt 0pt;"><span style="font-size:11pt;font-family:'IBM Plex Sans',sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">1. Load Packages</span></p><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:11pt;font-family:'IBM Plex Sans',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">&nbsp;R-Instat provides most of its back-end functionality through a set of R packages:</span></p><div dir="ltr" style="margin-left:0pt;" align="left">
library(databook)library(instatCalculations)library(instatExtras)library(instatClimatic)
--


</div><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:10pt;margin-bottom:10pt;"><span style="font-size:11pt;font-family:'IBM Plex Sans',sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">This gives documentation on all the databook options.</span></p></b><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
https://github.com/[IDEMSInternational/databook](https://github.com/IDEMSInternational/databook)
This is an R package containing assorted functions which are created for [R-Instat](https://r-instat.org/), a GUI-free front-end being developed for R. These functions are designed to provide standalone capabilities for various tasks within the R programming environment.

https://github.com/IDEMSInternational/instatCalculations
The instatCalculations package defines R6 classes and supporting functionality for the calculation system in R-Instat. It enables structured, modular, and reproducible workflows based on tidyverse-like logic but with full metadata integration and support for linked datasets.
This package provides the core engine behind R-Instat’s flexible calculation framework. It allows for:

Multi-step calculation pipelines
Reusable and composable calculations
Integration with metadata, grouping, and filters
Support for linked datasets and summary workflows, which in turn encourages working with multilevel data.

https://github.com/IDEMSInternational/instatExtras/tree/main
This is an R package containing assorted functions which are created for [R-Instat](https://r-instat.org/), a GUI-free front-end being developed for R. These functions are designed to provide standalone capabilities for various tasks within the R programming environment.