**This document is still in draft form and not yet complete**

## Introduction

Welcome to this R-Instat introductory tutorial. R-Instat is a free, menu
driven statistics software powered by R. It is designed to exploit the
power of the R statistical system, while simultaneously being as easy
to use as other traditional point and click statistics packages, 
through a menu and dialog-based design.

R-Instat is the first product developed under the African Data
Initiative (ADI), a collaborative project aiming to support improved
statistics and data literacy across Africa and beyond. The overall aim of the
African Data Initiative project stretches beyond producing this
software, however R-Instat is an important first step in
achieving change.

The original target audiences for R-Instat were described in the
[crowd funding campaign](https://chuffed.org/project/africandatainitiative) which
launched the development. We claimed there was a need for statistics
software that is easy to use, free and open source and encourages good
statistical practices.

The “Instat” in “R-Instat” refers to a simple statistics package first developed in the
1980s with similar aims and target audiences as R-Instat, and much of
the philosophy of R-Instat is inspired by Instat. Instat included a
special menu for the analysis of climatic data and R-Instat follows
this tradition, as well as including another special menu for the
analysis of public procurement data.

We have thought carefully about the R packages we use, but we have had
sometimes to deviate from ‘standard’ R code to achieve the
functionality of R-Instat. The R code, with the package names, can be
seen in R-Instat’s log window. R users might also find this feature
useful, for example, to learn the syntax of the[ggplot2](http://ggplot2.org/)package, which R-Instat’s graphics
dialogs use. We have made it easy to open the log file in an RStudio
script window for users who would like to transition into managing and
writing R scripts.

We **strongly recommend** following the [installation instructions](https://github.com/africanmathsinitiative/R-Instat/wiki/Installation-Guide) when installing R-Instat.
In this document, we focus on introducing you to using R-Instat once it is installed.

The ADI (R-Instat) Team
[R-Instat@AfricanMathsInitiative.net](mailto:R-Instat@AfricanMathsInitiative.net)

## Table of Contents

## Running R-Instat for the first time

Once you have installed R-Instat, it is time to open it!

When R-Instat runs for the very first time after installation, then if you have not used R
before, or an updated version or R has been installed, you may see the message box asking, *“Would you like to use
a personal library instead?”*.

> ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/personal%20library.png) 

&#8594; Click **Yes** for the software to proceed
to install the required R packages onto your computer into a folder in
your documents.

If you do not see this message box (and no errors appear) then you can
assume the R packages were installed correctly as it is likely you already
had the necessary folder structures.

When any command is taking a bit longer to run (in this case installing
packages), you will see the *“Sorry for the wait”* dialog box (above),
just to let you know R-Instat is still running and hasn’t frozen.

After clicking **Yes**, another message box may appear saying: “*Would you
like to create a personal library”*. 

&#8594; Please click **Yes** again to allow R to install packages to the specified folder.

> ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/personal%20library%20again.png  )

This very first time you use R-Instat may take several minutes, as
many R packages will be installed. Please be patient! After your first
use, this will be much faster as packages will already be installed.

Once the waiting dialog has disappeared you are ready to start using
R-Instat!

## Exploring R-Instat

This section provides an initial set of examples to help you become
familiar with R-Instat and its general features.

### 1. The Installation.

We hope it went smoothly. Please tell us. Currently R-Instat is a
Windows only software. Mac and Linux users could use a virtual Windows
machine to install it. We plan to make a cross platform version of
R-Instat in the future.

Once installed and opened you should see the screen that looks like
this:

| Fig. 1: R-Instat main Interface |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Introductory%20screen.png)|

### 2. A first task - Importing data from the library

&#8594; Go to ***File ⇒ Open From Library***. 

&#8594; Click on the ***From Package***
dropdown and choose ***ggplot2***. 

&#8594; Choose the first example,
***diamonds*** as shown in Fig. 8. You should see that a second
***Help*** button is now enabled, just below the list of datasets.

&#8594; Click on that button to get further information about the dataset.
This help is shown in a window in a browser. (It is the dataset used by 
Hadley Wickham, the author of ggplot2, for many of the
examples in his own documentation.)

| Fig. 2. Using a library dataset| |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/menu%20File%20open%20from%20library.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/dialogue%20Open%20from%20library.png)|

 

  ![](media/image21.png){width="3.5625in" height="3.25in"}

  

&#8594; Now return to the dialog, *select the **diamonds** dataset again* and
press ***OK***.  

| Fig. 3 The diamonds data |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/data%20diamonds.png)|

&#8594; Scroll to the bottom of the data to see it appears to have
just 1000 rows. It is just a window onto part of the data frame which is stored in full in R.

&#8594; Use <right click> on the bottom tab, Fig. 4.
&#8594; Choose the last option, namely **View Data**.  This is one way to see all the rows, also shown in Fig. 4.

| Fig. 4. Viewing a data set| |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/right-click%20bottom.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/R%20Viewer%20with%20dialonds.png)|

There are 10 columns (variables) of data in this file, of which 7 are **numeric** and 3  are **categorical**.  R calls categorical columns **factors** and they are denoted by an "f" after the column name.  These categorical columns are actually ordered, for example the second column, namely the **cut** of the diamonds ranges from **Fair** to **Ideal**.  Ordered categorical columns are denoted by "**(o.f)**" after the column name in R-Instat.

These data are already well prepared for analysis, so we go straight to R-Instat's Describe menu and show some graphs.
   
### 3. Some Graphs

&#8594; Go to ***Describe ⇒ One Variable ⇒ Graph**, Fig. 5.

&#8594; * ***Right-click*** in the variables selector and choose the option to **Add All**. (Or you can
just select all the columns and then click on ***Add***, Fig. 5.

| Fig. 5. One Variable graphs dialogue| |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/describe%20one%20variable%20graph%20menu.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20graph%20dialogue.png)|

In the dialog in Fig. 5 the radio button changed from ***Facets*** to
***Combine Graph***, see Fig. 6. That is because the selected variables are of
different data types. Some columns are categorical while others are numeric.

&#8594; Press ***OK*** to give the results also shown in Fig. 6.

| Fig. 6. One Variable graphs| |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20graph%20dialogue%20completed.png) width=200px height=200px | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variabel%20graph%20diamonds%201.png) width=50px height=50px|

You may already be familiar with boxplots?  We explain a little about them later, though this tutorial is primarily to show how to use R-Instat, rather than to teach statistics.

Often, the results from using a dialogue can be improved, so you wish to use it again. You could use the same menu options as in Fig. 5, but there is a quicker way.

&#8594; Click on the little dialogue picture on the toolbar, see Fig. 7, which takes you straight back to the previous dialogue.  (Or the next icon lets you return to any of the recently used dialogues.

| Fig. 7. Use the toolbar to return to a dialogue|Or to any of the recent dialogues |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Last%20dialogue.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Last%2010%20dialogues.png)|
  
You see the dialogue has "remembered" the settings just as you left it, when you pressed OK.  This is often what you want.

&#8594; But this time press the **Reset** button at the bottom of the dialogue, to clear all the settings.

&#8594; Then omit the first 4 variables and select the last 6, (from to put into the receiver.  

As these are all numeric columns the radio buttons on the right have permitted you to do a facetted graph, so you can see what this is!

&#8594; Also click on the checkbox to **Save Graph**.

&#8594; Name it **one-var diamonds**  (Notice you are including a "dash" and a space.)

&#8594; Now click **OK**

The dialogue didn't work.  Instead it gives a message that "The name cannot contain a space" (or a dash).  It is the name of an object in R and these are not allowed.

&#8594; Click on **OK** to clear the message box. 

&#8594; Change the name to **OneVarDiamonds** or perhaps **one_var_diamonds**, Fig. 8, and click **OK** again.

| Fig. 8. The One Variable Graph dialogue again|With a faceted graph |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20graph%20dialogue%20completed%20again.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variabel%20graph%20diamonds%202.png)|

This shows a **faceted** graph, Fig. 8.  This is a multiple graph where the y-axis, by default is the same for all the graphs.  This is often what is wanted for a multiple graph, because you don't then need the axis to be labelled for each variable.  However it isn't what we need here.  The different variables have very different scales and we need to reflect this in the graph.

&#8594; Return to the same dialogue again. 

&#8594; Click on the Graph Options button.

You now see a sub-dialogue with just 2 tabs, Fig. 9. One tab allows you to change the type of graph that is shown.

&#8594; Press on the tab labelled **Display** and then click on the **Free Scale Axis**

&#8594; Press on the **Return** button and then on **OK** again, to give the graph also shown in Fig. 9.

| Fig. 9. The One variable graph sub-dialogue| The next graph |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20graph%20sub-dialogue.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variabel%20graph%20diamonds%203.png)|

&#8594; Choose the **Describe > View Graph** dialogue to examine this last graph further, Fig. 10.

| Fig. 10. The Describe menu again|With the View Graph dialogue |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20menu%20view%20graph.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20view%20graph%20dialogue.png)|


&#8594;  Press OK to show the graphs in a separate (interactive) window, Fig. 11.  

&#8594; Hover over a particular graph to add numerical summaries automatically, Fig. 11.

| Fig. 11. The View Graph results|Including a numerical summary |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20view%20graph%20diamonds%20all.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20view%20graph%20diamonds%201.png)|
 
### 4. Some summaries 

Often analyses involve numerical as well as graphical summaries.  We show this in R-Instat with a further dialogue, which is also shown on the menu in Fig. 5

&#8594; Go to ***Describe ⇒ One Variable ⇒ Summarise***.

&#8594; Select all the variables again (as you did with for the first use of the Graph dialogue), Fig. 12.

&#8594; Press OK to give the results also shown in Fig. 12.

| Fig. 12. The One Variable Summarise dialogue|With some results |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20summary.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20one%20variable%20summary%20results.png){width="2.5in" height="2.5in"}|       

This is almost right, but the variable marked in a red box in Fig. 12 is not quite clear.  It has more than 7 levels (categories), so the remaining ones have been put together.

&#8594; Return to the last dialogue.

&#8594; In the dialogue, Fig. 12, change the **Maximum Factor Levels Shown** from 7 to 10.  Press **OK**.  

The levels are now all given for that factor column.

&#8594; Examine the correspondence between the values given for the x-variable in Fig. 12, with those for the boxplot for x in Fig. 11.  They are given together in Fig. 13 to help.

In Fig. 13 the correspondence of the median in the 2 summaries is marked.  Are any other values the same?  Is the correspondence useful to understand (or to teach) what a boxplot provides.

###5.  A small challenge 

&#8594; Return to the Describe > One Variable > Graph dialogue.  

&#8594; With the same 6 variables, from Depth to z, change from a boxplot to a Violin Plot (Don't worry that you may not know what a violin plot is!0

&#8594; Look at the curious shape (Fig. 13) for some of the variables, particularly for the one called **table**.  (This is showing something about the data that is not evident from a boxplot.)

| Fig. 13 Curious results from a violin plot |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20Violin%20plot%20Diamonds.png)|

&#8594; Examine this further?  (Hint consider the dialogue **Describe > One Variable > Frequencies**.)      

### 6. A more ambitious analysis

&#8594; Go to the ***Describe ⇒ Multivariate ⇒ Correlations*** dialog.  (Note that only the numeric columns are
visible for this dialog.)

&#8594; Select the **Multiple Columns** button at the top of the dialogue, Fig. 14. 

&#8594;  Select the first 2 variables (Carat and Depth) and the last two (y and z), Fig. 14
over. Then choose the ***Options button*** and .

&#8594; Click on the Options button to go to the sub-dialogue, Fig. 14. 

| Fig. 14. The Correlations dialogue|And sub-dialogue |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20correlations%20dialogue%20diamonds.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20correlations%20sub%20dialogue%20diamonds.png){width="2.5in" height="2.5in"}|       

&#8594; Select the ***Pairwise Plot***. Then press ***Return*** 

&#8594; Press ***OK*** to give the results shown in Fig. 15.

 | Fig. 15 Correlations |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20correlations%20diamonds.png)| 
  
### 7. Reflections

It is easy to follow instructions without being clear on the main points being covered.  We list here some of the points that have been covered:

* **File > Open from Library** was used to choose a data set for analysis.  Similarly the **File > Open** dialogue can be used to import your own data.
* The data were well organised and ready for analysis, so we used the **Describe** menu.
* Initial exploration of data often starts by examining variables one at a time.  So we started with the Describe > One Variable > Graph dialogue.
* In almost every dialogue the first step is to select the variables for analysis.  
* We often had to return to a dialogue to refine the analysis.
* The dialogues "remembered" their last settings, so small changes were quick to do.
* Some dialogues have sub-dialogues that give more options.
* On the statistical side it was very easy to produce "multiple graphs".  They are useful.
* Finally we wonder whether you consider Fig. 15 to be a
graph or a table?. It has some characteristics of both and the merging of these ideas is one reason
we have chosen to distinguish between **Describe** and **Model** in
the menus in R-Instat, rather than the more traditional **Graphics** and **Statistics**.

### 8. A second data set

This is daily climatic data from Dodoma in Tanzania, from 1935 to 2013.  (Footnote:  We are very grateful to the Tanzania Met Authority who have given permission for these data to be used for training purposes.)

&#8594; If the diamonds data are still in R-Instat then use **File > Close Data File**, Fig. 16.

&#8594; You will be asked if you are sure.  Respond **Yes**.

| Fig. 16. Closing the previous data file| To start again |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/File%20Menu%20Close%20Data%20File.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Data%20window%20No%20Data.png){width="2.5in" height="2.5in"}|       

&#8594; Use **File > Open from Library**. This time take the option to **Load from Instat Collection** and then press **Browse**.

&#8594; Choose **Climatic** and select the Excel file **Climatic_guide_datasets**.

&#8594; This Excel file has multiple sheets.  Choose the one called **Dodoma**, see Fig. 17 

 | Fig. 17 Opening the Dodoma sheet  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Import%20Excel%20Dodoma%20file.png)| 

An initial objective is to provide time series graphs for the annual mean temperatures, both maximum and minimum .  The data are daily, and hence have first to be organised for this analysis.  Hence dialogues in the Prepare menu will be used, to put the data in the "right shape" for the analysis.  

The data are shown in Fig. 18.  There are 28,855 observations.

One difference from the diamonds example above is that missing values are immediately visible in the data. 

| Fig. 18 The Dodoma daily data and a summary  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Data%20plus%20summary%20Dodoma.png)| 

&#8594; Use the Describe > One Variable > Summarise dialogue again, as in Fig. 12, to produce the summaries also shown in Fig. 18.

The results include the number of missing values, when they exist and over 8 thousand values are missing for the temperature columns.  (Hence, as this output was not evident in Fig. 12 it also follows that the diamonds data did not have any missing values.)

The rainfall data in Fig. 18 are from 1935.  Sometimes the stations added temperature records later.      
 
&#8594; Use the right-click option on the bottom tab to view the whole data, as shown earlier in Fig. 4.

&#8594; Scroll down these data to confirm that the temperatures started from 1958.

We hope you enjoy, or at least tolerate, the steps below.  Often preparing the data for analysis takes most of the time.  We have tried to make the Prepare menu in R-Instat as simple to use as possible.  There are 5 steps to go through even for the simple tasks here.  But there is a "silver lining" at the end, as we explain in Section 10!

Often the preparation of the data includes calculating further columns.  

&#8594; Open the **Prepare > Calculations > Calculate** dialogue as shown in Fig. 19.  

| Fig. 19. The prepare menu| With the calculate dialogue|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/menu%20prepare%20calculations.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Calc%20Dodoma%20red.png){width="2.5in" height="2.5in"}|

This is designed to be a column calculator.  It has multiple keyboards.

&#8594; Click on the control that currently says Basic and choose Logical and Symbols.  An additional keyboard opens as shown in Fig. 19.

&#8594; **Double-click on the Year** column, (or click and press Add) to put it into the formula field at the top of the dialogue.

&#8594; Complete the formula by adding **> 1957**, so it reads **Year > 1957**, see Fig. 19.

&#8594; Click on the **Try** button and it should give the result FALSE, FALSE, FALSE... as in Fig. 19, because the first rows of data are from 1935 - hence not more than 1957!

&#8594; Give a name for the new column to save the results, like **YrTemp**.  Then press **OK**.

This should produce a new column of data.

The next step is to apply a filter, so the data for analysis only start in 1958, i.e. when the new column just produced is TRUE.  Many common tasks from the Prepare menu are quickly accessible through a special right-click menu which is also shown now. 

&#8594; Put the cursor in the row with the names and right-click, Fig. 20.

&#8594; Choose the Filter dialogue from this menu, Fig 20.
  
| Fig. 20. The right-click menu| To choose a filter|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/right%20click%20menu.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20filter%20dialogue.png){width="2.5in" height="2.5in"}|

&#8594; Click on the button in Fig. 20 to **Define New Filter**.

&#8594; In the sub-dialogue, choose the YrTemp column. Cand complete the condition so it reads **YrTemp == TRUE** 

(Note the **==** is not a mistake, and the word **TRUE** must be in capital letters, Fig. 21)

| Fig. 21 Specifying the filter | And then applying it|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Filter%20sub-dialogue.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Filter%20dialogue%20completed.png){width="2.5in" height="2.5in"}|

&#8594; Press the button to **Add Condition**, Fig. 21 and then press **Return**.

&#8594; On the main filter dialogue, Fig. 21, press OK to apply the filter.

Note in the data the first column, with the row numbers, is now in red and the first one is row 8402, 1 January 1958.

The third preparatory step is to change the Year column, which is numeric, into a category, or  factor type of column.  

&#8594; Go to the **Year** column and to the top (name) row.  **Right-Click**, Fig. 22.

&#8594; Click on **Convert to Ordered Factor**.  

| Fig. 22. Converting the Year column to an ordered factor| The resulting data|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/right%20click%20for%20factor%20Dodoma.png) {width="100" height="100"} | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Dodoma%20data%20ready%20for%20the%20summaries.png) {width="100" height="100"}|

The daily data are now ready to be summarised to produce the yearly means.

&#8594; Open the **Prepare > Column: Reshape > Column Summaries** dialogue, Fig 23.

| Fig. 23. Menu for Column Summaries| With the resulting dialogue|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20menu%20Reshape.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Column%20Summaries%20Dodoma%20Red.png){width="2.5in" height="2.5in"}|

&#8594; Complete the dialogue as shown in Fig. 23, i.e. Tmin and Tmax into the main receiver, Year into the other receiver, and the option ticked to Omit Missing Values.

&#8594; Then press the Summaries button to move to the sub-dialogue, Fig. 24.

&#8594; Complete the sub-dialogue as shown in Fig 24, i.e. with only two summaries for the **N Not Missing** and the **Mean**. Then press **Return**.

&#8594; Press OK to produce the summaries, Fig. 24.

| Fig. 24. Summaries sub-dialogue| With the resulting data|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Column%20Summaries%20Sub-Dialogue%20Dodoma%20red.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Dodoam%20data%20frames%20with%20annual%20summaries.png){width="2.5in" height="2.5in"}|

Fig. 24 also shows we now have 2 data frames, one at the daily level and the other with the annual summaries.  This second data frame is what is needed for the graphs.  

### 9 Producing the graphs    

We have one final small preparatory step to do first.  This is because the Year column in the Summary data is a factor column.  For the graphs we need it to be numeric.  It is often convenient to have both!

&#8594; Use **Prepare > Calculate > Duplicate Column** (or right click and choose the appropriate item.)

&#8594; Complete the dialogue as shown in Fig. 25.  Press **OK** to produce another column called **Year1**.

&#8594; **Right click** on the **Year1** name and make the column **numeric** Fig. 25.

| Fig. 25. Duplicating a column| Making the resulting column numeric|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Prepare%20Duplicate%20column.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/right%20click%20for%20numeric%20Dodoma.png){width="2.5in" height="2.5in"}|

At last we are ready to produce the graphs.

&#8594; Use **Describe > Specific > Line Plot**, Fig. 26. 

&#8594; Complete the dialogue as shown in Fig. 26 for the **mean_Tmax**. Press **OK**.

| Fig. 26. The line plot menu| And the dialogue|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Menu%20Describe%20Specific%20red.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Describe%20Specific%20Line%20Plot%20Dodoma%20red.png){width="2.5in" height="2.5in"}|

The resulting graph is shown in Fig. 27.

&#8594; Return to the Line Plot dialogue and swap mean_Tmin for mean_Tmax.  Press OK to give the second graph also shown in Fig. 27 

| Fig. 27. The graph for Tmax| And for Tmin|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Graph%20for%20mean%20Tmax%20Dodoma.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Graph%20for%20mean%20Tmin%20Dodoma.png){width="2.5in" height="2.5in"}|

### 10. Saving the data

Before using a different data set save these data, so you
could resume later. 

&#8594; Use the ***File ⇒ Save As*** dialog, Fig. 28. Choose the option **Save Data As**. 

&#8594; Press on **Browse** in the dialogue, Fig. 28. Choose a suitable directory and name.  Press **OK** when you return to the Save Data dialogue.

| Fig. 28. Saving the data set| |
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/file%20Menu%20Save%20As.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/File%20Save%20As%20Dodoma%20Tutorial.png){width="2.5in" height="2.5in"}|

The RDS extension is added, to signify it is saved as
an R data file. This is the "silver lining" we mentioned in Section 8.  Once the data have been organised the resulting file, with the two data frames, can be opened in the future, and the analysis can then be continued.  

### 11. More data and more Windows

&#8594; If you are continuing from the previous example then use **File > Close Data File** as before, Fig. 16.

&#8594; Go to ***File ⇒ Open From Library***. 

&#8594; Press on **Load from R** and select the package **sjmisc**.  

&#8594; Select the dataset called **efc** and press **OK**.

This loads a dataset that was originally in the statistics package SPSS.  The data are a subset from a large European project on caring for the elderly.  The full questionnaire is available here https://www.uke.de/extern/eurofamcare/documents/deliverables/cat_uk.pdf
and Fig. 29 shows part of one page.

| Fig. 29 The survey on caring for the elderly by family members  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/EUROFAMCARE%20questions.png)| 

Fig. 30 shows a sample of the efc data in R-Instat.  The names of the variables can be explained by comparison with Fig. 29.  For example with the variable called **c82cop1** the **c** signifies it is a question about the carer.  The **82** is because it was question 82 in the questionnaire (Fig. 29) and **cop1** is because it was the first question concerning coping.  Hence, in Fig. 30, the name e17age is the age of the elderly person being cared for.

| Fig. 30 The efc data  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/efc%20data%20in%20R-instat.png)| 

More information is needed to be able to analyse this sort of data.
  
&#8594; Choose View > Column Metadata or click on the icon with an i in the toolbar.

&#8594; Edit the size of this window so it looks similar to Fig. 31.

| Fig. 31 The column metadata  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/column%20metadata%20efc%20data.png)| 

Three items from Fig. 31 are as follows:
* The column names also have a label.  This is often the question in the questionnaire. 
* All the columns are currently **numeric**.
* The categorical columns have a set of **value labels**, e.g. male = 1, female = 2.

In R and hence R-Instat the categorical columns are called **factors**.  

These category columns are now to be changed into factors.  

&#8594; Go to the **number 2**, i.e. the left hand side of the second row (2 e15relat). **Right-click** and choose the option to **Convert to Factor**.

&#8594; **Repeat** for all the category columns in the data set.  You can mark multiple columns and convert them together, Fig. 32.

&#8594; To understand factors in R-Instat a little more **go to c175empl**.  **Right-click on the number 18** and choose **Levels/Labels**.  (If that option isn't enabled, then you haven't yet made that column into a factor, so do that first.)  The result is shown in Fig. 32.

Notice that in Fig. 32 the numbers **0 and 1** are now called **Levels**, while **no and yes** are the **Labels**.

| Fig. 32. Converting columns into factors| The Levels/Labels dialogue|
| ------------- |-----------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/changing%20efc%20columns%20to%20factors.png) | ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/Levels%20Labels%20dialogue.png){width="2.5in" height="2.5in"}|

These data are now ready to produce tables and graphs.  

&#8594; Close the Column metadata window, either by clicking on the icon in the toolbar, or from the View menu.

Start with 2 familiar dialogues from earlier, as examples try: 

&#8594; Use **Describe > One Variable > Summarise**.  Add **all the columns** and press **OK**.

&#8594; Use **Describe > One Variable > Graph**. Choose the 9 columns from **c82cop1 to c90cop9** and press **OK**.
  
Of course many analyses are possible.  For example:

&#8594; Use the Describe > Specific > Boxplot dialogue to produce the grph in Fig. 33 of the number of hours of care against the level of dependency.    

| Fig. 33 The efc data with factors and boxplots  |
| ------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Introductory-Tutorial/efc%20data%20with%20factors%20and%20boxplots.png)| 


  
  
 







### Looking at the R commands

We are aiming for R-Instat to be accessible for beginners to statistics
packages - but we assume that some of you may have some familiarity with
R already. If not, then read, but omit this next task.

Go to ***View ⇒ Log Window***. Copy the contents from the top to at
least the first line that says ***mosaic*** (as shown in the Fig 3).
Then open R (or an R environment like RStudio) and paste the contents.
You should get the same graph.

  Fig. 3 Copying contents in log window
  ![https://lh3.googleusercontent.com/tnYICMQy2n3zGPczAsWU5Uocq3gKHel-Y9WnD1YYwuPcKcNfSyqhZMR2PUe9AvS67Whw3xWfBegVI1qnfYTRzEClDwU9zfJWt9zGKVPHryJCECwZtm5IDCKUz6br1Afk8QHztPq1](media/image6.png){width="4.10494094488189in" height="3.096953193350831in"}

We are keen to encourage more experienced users to consider starting an
analysis in R-Instat and finishing in R if they need to.

And, in addition, if things go wrong, you could try running the last
commands in R, or send us the R code that was generated and didn't do
what you wanted.

### 12. Saving your data again

If you have followed this exploration then you now have 3 unconnected
data frames in R-Instat. An analysis will often have multiple data
frames, but usually they will be connected, e.g. from a multilevel
survey, or in situations with primary data together with another data
frame containing summary values. Unconnected data would usually be in
separate analyses.

The most common situation is to save the current data so the analysis
can be resumed on a later occasion.

  Fig. 12 Saving or exporting data and other aspects of an analysis
  ![](media/image35.jpg){width="3.0196741032370955in" height="2.690255905511811in"}

Within R-Instat the data frames plus the associated metadata are
stored in an “Instat object”. If you save graphs or models, then these
are added, as further metadata, to their corresponding data frame and
will also be saved.

You may also wish to save the contents of the output window, or the
log file of R commands, using the menu options shown in Fig. 12.

An alternative is to export data, etc. This option is also shown in
Fig. 12. The data from a single data frame can be saved, Fig. 12a, as
an RDS file to use in R, or in a wide range of other formats such as
Excel, csv, SPSS or Stata.

  Fig. 12a Exporting data
  ![](media/image37.jpg){width="3.046580271216098in" height="1.2569805336832895in"}

## An R-Instat Snapshot

We provide a short description of where we are, menu by menu, and
where we are heading in future versions.

a)  **File Menu** You should be able to import data from a wide range of
    software, thanks to the **rio** R package, which is included for
    import and export. As shown above, we have now resolved how to
    import value labels from SPSS and Stata.

b)  **Different sized files.** We are reasonably happy with the way long
    datasets are handled. In previous versions we faced speed issues
    and timeout errors which crashed R-Instat when using wide data
    sets. From Version 0.4 we have a substantial speed improvement for
    wide data sets. The introduction of a maximum columns to display
    has largely eliminated the occurrence of timeout crashes.

c)  **Spreadsheet Operations.** We are fairly happy with the way the
    spreadsheet is working, including right click menus for users
    familiar with spreadsheet packages. The speed of refreshing the
    grid has significantly improved in this version. The spreadsheet
    is just a window onto your data, the default is to display only
    the first 1000 rows and 30 columns. This can be changed in the
    options. We would like to add **paste** facilities in the
    spreadsheet in future versions.

d)  **Prepare menu** This is reasonably complete. There are good
    facilities for calculating new columns, for dealing with numeric
    and factors and also some for manipulating text and date columns.
    Merging and stacking facilities have been enhanced for this
    version. The dialogs for filtering, appending and unstacking data
    are also there, and will be enhanced further. We can now cope with
    labelled data (from SPSS or Stata, as described above), but have
    yet to add facilities for multiple missing value codes.

e)  **Prepare menu continued.** We also have dialogs to manage keys and
    links between data frames and to manage R objects, e.g. graphs,
    models, and filters. These will be enhanced in later versions

f)  **Describe menu.** You can summarise data quite well, and we now
    have some dialogs for tables with html output. We have spent a
    long time on graphics and have recently managed to implement
    facilities for the powerful ***themes*** component of ggplot2.
    This is still to be improved further as will other ggplot
    features, particularly adding to our list of available geoms..

g)  **Model menu.** There is still a lot to be added here. We are happy
    with the structure of the menu, but improvements are needed for
    the output from the fitting, the range of models that can be
    processed, and also the facilities for choosing and using the
    models.

h)  **Climatic menu.** A lot of work has been done on general facilities
    which relate to climatic data, such as handling dates and
    calculating and summarising columns. We have begun implementing
    tailored products, such as the inventory plot dialog, start of the
    rains and spells and many more are almost complete, such as
    extremes.

i)  **Procurement menu.** This is for the analysis of procurement data
    to study corruption risks. It is currently tailored to the
    procurement data available in the R-Instat library. An expansion
    of these facilities will be in future versions.

j)  **Help menu.** There is a lot to do here to have good help
    facilities. We will also add tooltips in dialogs. We have started
    to produce a series of short videos to explain a range of aspects
    concerning the use of R-Instat which will be available to users.

Now you are "on your own"! We hope you will enjoy playing with
R-Instat and look forward to your reflections and feedback.

## Feedback and reporting bugs

R-Instat is still under active development with many improvements and
new features planned for future versions. We appreciate feedback you can
have to help us improve R-Instat. There are several ways you can provide
your feedback:

1. For general feedback you can contact us via email at
[R-Instat@AfricanMathsInitiative.net](mailto:rinstat@africanmathsinitiative.net).

2. Our [issues
page](https://github.com/africanmathsinitiative/R-Instat/issues) on our
[GitHub](https://github.com/africanmathsinitiative/R-Instat/) account
can be used to report specific bugs or suggestions and this is the most
direct way to contact the development team. Note that our issues page is
publicly visible to anyone. It can be accessed here:
<https://github.com/africanmathsinitiative/R-Instat/issues>. Click the
green **New Issue** button on the right side to send your message.

When reporting a bug or problem, it’s most helpful to us if you can be
as specific as possible and detail how to reproduce the bug, pasting the
R code from the log file and attaching data if possible.

R-Instat Team, African Data Initiative