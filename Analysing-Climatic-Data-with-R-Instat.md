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

In climatic analyses it is often useful to transform the data first, i.e. to add further columns to the data frame.  Often, as here, you use the Climatic menu.  After all it is designed to make climatic analyses as easy as possible.    
Sometimes the transformation (or analysis) is not possible from the climatic menu.  The task may still be possible using the more general facilities for the analysis.  We illustrate here by producing the same column of rain days, using the general dialogues.
* Use **Prepare > Column: Calculate > Calculations**, Fig 8.

|Fig. 8 Prepare > Column: Calculate > Calculations|Fig. 9 Choosing the logical keyboard|  
|-------------------------------------------------|------------------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig8.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig9.png)|

* In the calculator click on the **pull-down, labelled Basic** and choose the Logical keyboard, Fig. 9.

The calculator expands to show an additional keyboard, Fig. 10.

|Fig. 10 Completing the Calculate dialogue|Fig. 11 The new variable|  
|-----------------------------------------|------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig10.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig11.png)|

* In Fig. 10 choose the variable called **Rain**.  Double-click, or **press on the Add button** to put it into the expression.  
* **Press on >** symbol and then on 0.85, Fig. 10. The expression is therefore **Rain > 0.85**.    
* Press the Try button, Fig. 10, to check you have a valid expression.  

This should show FALSE for the first few rows of data, Fig. 10.  This is because they are dry days, i.e. Rain is 0, and hence is less than 0.85mm.  
If it said: “Command produced an error or no output to display.”, then you need to correct the expression.    
* Save the result into a **column called Rainday**, Fig, 10 and press **Ok**.

The result is shown in Fig. 11 for a few of the days.  
* **Scroll down** in the data to confirm, Fig. 11, that when there is rain of more than 0.85mm the new column is TRUE.  Otherwise it is FALSE.  This is an example of a logical variable in R.  It is used in just the same way as the column called count, because TRUE is interpreted as 1, and FALSE = 0.
    
So, as we show below, either of these variables can be used to give the total number of rain days. can total the number of TRUE values each year, to give the number of rain days.

# 4)	Summarising the data
Now move back to the **Climatic > Prepare** menu in R-Instat 
* Select **Climatic > Prepare > Climatic Summaries**, Fig. 12.

|Fig. 12 Climatic > Prepare menu|Fig. 13 Climatic Summaries|  
|-------------------------------|--------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig12.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig13.png)|

* Select the **Rain** column as the element, Fig. 13.  
* Click on the checkbox to **Omit Missing Values**.  (Otherwise the summary is set to Missing whenever there is any missing day in the year.)  
* Press the **Summaries** button to produce the sub-dialogue in Fig. 14.  
* **Untick N Non Missing and N Total**, and tick **N Missing**, Fig. 14  

|Fig. 14 Summaries sub-dialogue|Fig. 15 Day of Year sub-dialogue|  
|------------------------------|--------------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig14.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig15.png)|

* Press on **Return** to go back to the main dialogue, Fig. 14.

If we wanted the rainfall totals for the whole year, then we could now click on Ok.  But we choose them for the season, which we define as from March to October.
* So, **click on Day Range** in Fig. 13.  
* Change the **From** month to **March** and the **To** month to **October**, Fig. 15.
* Press **Return** to go back to the main dialogue, Fig. 13; then press **Ok**.

This has produced a new data frame, with 116 rows, because there are 116 years of data in the 2 stations together.
* Return to the last dialogue – use the **icon on the toolbar**, or use **Climatic > Prepare > Climatic Summaries** again.
* Change the element to **Raindays**, Fig. 16.
* Press on the **Summaries** button, Fig. 16 and **untick the checkbox** to produce **N Missing**. 
* Press **Return** on the sub-dialogue and then **Ok**.

|Fig. 16 Climatic summaries again|Fig. 17 Resulting summaries|  
|--------------------------------|---------------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig16.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig17.png)|

The results are in Fig. 17.  For example, in 2016, Kankan had 1333mm total between March and October from 92 rainy days.  
The early years at Koundara also have many missing values.  There is an option in the Climatic Summaries dialogue to cope with this.  But we illustrate here with another method.
* Use the **Prepare > Column: Calculate > Calculations** dialogue again.  You can **recall the last 10 items** from the toolbar.
 
Complete the calculation as shown in Fig. 17. Then any year with more than 29 missing days will have the result set to missing.  
This is not so easy, so numbers are included in Fig. 18 to provide the order, as follows:
* **Step 1**: Check you are on the correct data frame.  It is Guinee2 by Station_year.
* **Step 2**: Press on the **ifelse** function.
* **Step 3**: Select the column called **count_missing_rain**.
* **Step 4**: Press on the **“>” sign**, and add **29** to the formula.
* Type **<comma> then NA and then another <comma>**.
* **Step 5**: Select the column called sum_Rain.
* **Step 6**: Check the formula is now **ifelse(count_missing_Rain > 29 , NA , sum_Rain)**.
* **Step 7**: Rename the resulting column as **raintot**.

|Fig. 18 Setting summary data to missing|Fig.19 Resulting data|  
|---------------------------------------|---------------------|  
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig18.png)|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/Climatic%20Guide%202/fig19.png)|


