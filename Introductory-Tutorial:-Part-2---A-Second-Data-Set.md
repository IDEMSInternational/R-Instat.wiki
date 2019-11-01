## Introduction
This tutorial guide follows on from Part 1 of the introductory tutorial. We recommend starting with Part 1, although this part is independent of the data and steps from Part 1.
 
### 1. The Dodoma data set
This is daily climatic data from Dodoma in Tanzania, from 1935 to 2013.  (Footnote:  We are very grateful to the Tanzania Met Authority who have given permission for these data to be used for training purposes.)

* If the diamonds data are still in R-Instat then use **File > Close Data File**, Fig. 16.

* You will be asked if you are sure.  Respond **Yes**.

| Fig. 16. Closing the previous data file| To start again |
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/File%20Menu%20Close%20Data%20File.png" width="300" height="300"> | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Data%20window%20No%20Data.png" width="300" height="300">|       

* Use **File > Open from Library**. Take the option to **Load from Instat Collection** and then press **Browse**.

* Choose **Climatic** and open **Tanzania**.

* Open **dodoma.RDS**.

* Click **Ok** to open in R-Instat, see Fig. 17. 

 | Fig. 17 Opening the Dodoma sheet  |
| ------------- |
| ![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/dodoma.png)| 

An initial objective is to provide time series graphs for the **annual mean temperatures**, both maximum and minimum .  The data are daily, and have first to be averaged to an annual level.  

The first step is to **change the Year column**, which is numeric, into a category, or **factor** type of column.  

* Go to the **Year** column and to the top (name) row.  **Right-Click**, Fig. 18.

* Click on **Convert to Ordered Factor**.  

| Fig. 18. Converting the Year column to an ordered factor| The resulting data|
| ------------- |-----------|
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/dodoma2.png) | ![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/dodoma3.png)|

The daily data are now ready to be summarised to produce the yearly means.

* Open the **Prepare > Column: Reshape > Column Summaries** dialogue, Fig 19.

| Fig. 19. Menu for Column Summaries| With the resulting dialogue|
| ------------- |-----------|
|![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/dodoma5.png) | ![](https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/dodoma4.png)|

* Complete the dialogue as shown in Fig. 19, i.e. **tmin and tmax** into the main receiver, **year** into the other receiver, and the option ticked to **Omit Missing Values**.

* Then press the **Summaries button** to move to the sub-dialogue, Fig. 20.

* Complete the sub-dialogue as shown in Fig 20, i.e. with only two summaries for the **N Not Missing** and the **Mean**. Then press **Return**.

* Press **OK** to produce the summaries, Fig. 20.

| Fig. 20. Summaries sub-dialogue| With the resulting data|
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Prepare%20Column%20Summaries%20Sub-Dialogue%20Dodoma%20red.png" width="400" height="400"> | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Dodoam%20data%20frames%20with%20annual%20summaries.png" width="400" height="400">|

Fig. 20 also shows we now have **2 data frames**, one at the daily level and the other with the annual summaries.  This second data frame is needed for the graphs.  

### 3. Producing the graphs    

We have one final small preparatory step to do first.  This is because the Year column in the Summary data is a factor column.  For the graphs we need it to be numeric again.  It is often convenient to have both!

* Use **Prepare > Calculate > Duplicate Column** (or right click and choose the appropriate item.)

* Complete the dialogue as shown in Fig. 21.  Press **OK** to produce another column called **Year1**.

* **Right-click** on the **Year1** name and make the column **numeric** Fig. 21.

| Fig. 21. Duplicating a column| Making the resulting column numeric|
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Prepare%20Duplicate%20column.png" width="400" height="400"> | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/right%20click%20for%20numeric%20Dodoma.png" width="400" height="400">|

At last we are ready to produce the graphs.

* Use **Describe > Specific > Line Plot**, Fig. 22. 

* Complete the dialogue as shown in Fig. 22 for the **mean_Tmax**. Press **OK**.

| Fig. 22. The line plot menu| And the dialogue|
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Menu%20Describe%20Specific%20red.png" width="400" height="400">  | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Describe%20Specific%20Line%20Plot%20Dodoma%20red.png" width="400" height="400"> |

The resulting graph is shown in Fig. 23.

* Return to the Line Plot dialogue and swap **mean_tmin** for **mean_tmax**.  Press **OK** to give the second graph also shown in Fig. 23 

| Fig. 23. The graph for Tmax| And for Tmin|
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Graph%20for%20mean%20Tmax%20Dodoma.png" width="400" height="400"> | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/Graph%20for%20mean%20Tmin%20Dodoma.png" width="400" height="400">|

### 4. Saving the data

Before using a different data set save these data, so you could resume later. 

* Use the **File > Save As** dialog, Fig. 24. Choose the option **Save Data As**. 

* Press on **Browse** in the dialogue, Fig. 24. Choose a suitable directory and name.  Press **OK** when you return to the Save Data dialogue.

| Fig. 24. Saving the data set| |
| ------------- |-----------|
|<img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/file%20Menu%20Save%20As.png" width="300" height="300">  | <img src="https://raw.githubusercontent.com/africanmathsinitiative/R-Instat-Help/master/wiki/Introductory-Tutorial/File%20Save%20As%20Dodoma%20Tutorial.png" width="450" height="300"> |

The RDS extension is added, to signify it is saved as
an R data file. This is the "silver lining" we mentioned in Section 1.  If done well, the data only have to be organised once.  Then the resulting file, with the two data frames, can be opened in the future, and the analysis can be continued.

### 5. Next steps
There are more analyses that can be explored with this data in R-Instat and we encourage you now to try. The next part of the tutorial focuses on working with labelled data.

### 6. Feedback and reporting bugs

R-Instat is still under active development with many improvements and
new features planned for future versions. We appreciate feedback you can
have to help us improve R-Instat. There are several ways you can provide
your feedback:

1. For general feedback you can contact us via email at R-Instat (at) AfricanMathsInitiative.net

2. Our [issues
page](https://github.com/africanmathsinitiative/R-Instat/issues) on our
[GitHub](https://github.com/africanmathsinitiative/R-Instat/) account
can be used to report specific bugs or suggestions and this is the most
direct way to contact the development team. Note that our issues page is
publicly visible to anyone. It can be accessed here: 
[https://github.com/africanmathsinitiative/R-Instat/issues](https://github.com/africanmathsinitiative/R-Instat/issues). Click the
green **New Issue** button on the right side to send your message.

When reporting a bug or problem, it's most helpful to us if you can be
as specific as possible and detail how to reproduce the bug, pasting the
R code from the log file and attaching data if possible.

R-Instat Team, African Data Initiative