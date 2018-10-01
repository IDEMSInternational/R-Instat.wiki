# 1)	Introduction
R-Instat is designed as a general statistics package.  All the calculations are made through the statistical system called R.  In addition, there is a special climatic menu.
Currently the methods are in the climatic menu are mainly designed for daily data.  This guide uses an example of daily data for two stations in Guinee (Conakry) each of which was supplied with four elements.  These data are in the R-Instat library and hence the examples in this guide can be followed by users who wish.
The guide called “Preparing climatic data for analysis” covers the initial stages, up to the facilities for quality control of the data.  This guide continues with the production of climatic summaries and graphs. 
# 2)	Acknowledgement
We gratefully acknowledge the permission of the Guinee Met Service for their permission to use their data in preparing this guide, and to allow their data to be added to the R-Instat library.  
# 3)	Adding a new variable
If you went through the first guide, then you will have your own copy of the file called Guinee2.rds.    
* **Open this file**, either from where you saved it, or from the Instat library:
* (If from the Instat library use **Open From Library > Load from Instat Collection > Browse > Climatic > Guinee** and open the file called **Guinee2.rds**, Fig. 1
  
|Fig. 1 The Guinee data|Fig. 2 The column metadata|  
|----------------------|--------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig1.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig2.png)|

* On the toolbar press the _**icon with an i**_ for information, see above.
    
This shows the Column Metadata, Fig. 2.  In the metadata, each row gives information about a variable, or column, in the actual data. 
 
Check that the information includes the Climatic Type, i.e. that these data have been prepared for a climatic analysis.  If not, then see Appendix 1.  
* Press the same button again, or the _**toolbar button with the curly arrow**_, see above, to reset the windows to their default positions.
  
In the climatic menu, Fig. 3, the previous guide covered the use of the Dates, Define Climatic and the Check Data menus.  We review an example of the inventory briefly, because it will help guide the climatic analyses later.    
* Select **Climatic > Check Data > Inventory**, Fig. 3.

|Fig. 3 Climatic > Check Data > Inventory|Fig. 4 Plot for the rainfall|  
|----------------------------------------|----------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig3.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig4.png)|

* Complete the dialogue as shown in Fig. 4.  
* Press Ok to give the results shown in Fig. 5.  

|Fig. 5 Seasonal patterns of the rainfall data|  
|---------------------------------------------|
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig5.png)|

Our concern is the missing data, particularly in Kankan There are missing data in 4 or 5 years, that are in the dry period of the year and hence would not affect the annual totals particularly.  
	
A second preliminary step is to facilitate calculating the number of rain days in the year.  We show two ways this can be done.
* Use **Climatic > Prepare > Transform**

This dialogue should be set to the first button at the top, namely Count.  
* Add the **rainfall column**, so the dialogue is as shown in Fig. 6.  
* **Press Ok**.  This produces a new column which is 1 whenever there is a rain day, and zero otherwise, Fig. 7.  

|Fig. 6 Dialogue for the Count of rain days|Fig. 7 The resulting variable|  
|------------------------------------------|-----------------------------|
|                                          |![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig7.png)|

