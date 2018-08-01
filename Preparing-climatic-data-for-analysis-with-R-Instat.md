# 1)	 Introduction
R-Instat is designed as a general statistics package.  All the calculations are made through the statistical system called R.  In addition, there is a special climatic menu.  
In the future we plan for the climatic menu to facilitate the analysis of climatic data at any scale, e.g. from an automatic station.  Currently the methods are particularly designed for daily data.  This guide uses an example of daily data for 2 stations in Guinee (Conakry) each of which was supplied with 4 elements.  These data are in the R-Instat library and hence the examples in this guide can be followed by users who wish to do so.

# 2)    Acknowledgement
We gratefully acknowledge the permission of the Guinee Met Service for their permission to use their data in preparing this guide, and to allow their data to be added to the R-Instat library.  

# 3)	Getting the data into shape
We first open the data in roughly the form it was originally presented.  This is in 2 Excel files and hence we start by showing the data in Excel, rather than in R-Instat, Fig. 1. 
 
|Fig 1. The Data for one station in Excel |
|------------------------------------------|
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig1.png)|

|Fig 2. The shape used by R-Instat|
|----------------------------------|
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig2.png)|

The data are in the right “shape” for R-Instat, i.e. one row of data for each day.  The data for this station start in 1950 and continue to 2016 or 2017.  
This is not always the case and in Appendix 1 we consider how to transform data that start in different “shapes”.  
If your data are already in the right “shape”, as shown in Fig. 2 (and also Fig. 22) then you could jump to Section 4 of this guide.  This shape has the 4 elements and both stations in the same data frame.  The elements in Fig. 2 are in successive columns.  The stations are one below the other, with the first column in Fig. 2 giving the station name.  
There are also 4 sheets in the Excel file, Fig. 1, with a different element on each sheet.
If the analysis is only for a single element, and for just this one station, then these data can be imported into R-Instat as shown below, and then continuing with Section 4.  However, many analyses benefit from the data in these 4 sheets being merged into a single file. They can also be combined with those from the second station.  That is what we show here.  
Our aim is for the four elements, for both stations, to be in a single sheet or data frame.  
* **Go into R-Instat**.  
* Use **File > Open from Library** to open the data file, see Fig. 3. 
   
(That is because these data are in the Instat library.  For your own data use **File > Open** instead and look for the file.)    

|Fig 3. File > Open from library| 
|--------------------------------| 
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig3.png)| 

|Fig 4. Load from the Instat Collection|  
|---------------------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig4.png)|  

 	 
* Click on **Load from Instat collection**, Fig. 5.
* Click **Browse**, then choose **Climatic** and then **Guinee**.  

|Fig. 5 Choose the Excel file|  
|-----------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig5.png)|

|Fig. 6 The resulting dialog|  
|---------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig6.png)|

* Choose the file called **Kankan.xlsx** and **click on Open**, Fig, 5.  
* **Examine the dialogue**, Fig. 6.  Do NOT yet click OK.  The current Excel sheet is not ready to import.
  
One issue is clearer from another look at the data in Excel in Fig. 1.  The first row is a heading, and the variable names are in row 2 of the sheet.    
* Change the **Rows to Skip to 1**, Fig. 6.  
* **Change the name** of the resulting data frame to **Tmin**. The results now look as in Fig. 7.  

|Fig. 7 The data ready to import|  
|-------------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig7.png)|  

|Fig. 8 Data in R-Instat|  
|------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/climatic-guide-1/fig8.png)|  

	

  
