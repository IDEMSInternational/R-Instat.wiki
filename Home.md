I am starting by looking at labels in R-Instat.  When we demonstrated R-Instat to SSD in the Autumn one question was whether we could import data from SPSS (or Stata) into R and keep the variable and value labels.  I first explain what they are in SPSS - which is the standard package for survey data analysis:  This is from <http://www.theanalysisfactor.com/variable-labels-and-value-labels-in-spss/>
### Variable Labels and Value Labels in SPSS
by KAREN

SPSS Variable Labels and Value Labels are two of the great features of its ability to create a code book right in the data set.  Using these every time is good statistical practice.
SPSS doesn’t limit variable names to 8 characters like it used to, but you still can’t use spaces, and it will make coding easier if you keep the variable names short.  You then use **Variable Labels** to give a nice, long description of each variable.  On questionnaires, I often use the actual question.

There are good reasons for using Variable Labels right in the data set.  I know you want to get right to your data analysis, but using Variable Labels will save so much time later.

1. If your paper codesheet ever gets lost, you still have the variable names.

2. Anyone else who uses your data–lab assisitants, graduate students, statisticians–will immediately know what each variable means.

3. As entrenched as you are with your data right now, you will forget what those variable names refer to within months.  When a committee member or reviewer wants you to redo an analysis, it will save tons of time to have those variable labels right there.

4.  It’s just more efficient–you don’t have to look up what those variable names mean when you read your output.

The really nice part is SPSS makes Variable Labels easy to use:

And On the output, SPSS allows you to print out Variable Names or Variable Labels or both.  I usually like to have both.  

Value Labels are similar.  But Value Labels are descriptions of the values a variable can take.  Labelling values right in SPSS means you don’t have to remember if 1=Strongly Agree and 5=Strongly Disagree or vice-versa.  And it makes data entry much more efficient–you can type in 1 and 0 for Male and Female much faster than you can type out those whole words, or even M and F.  Then by having Value Labels, your data and output still give you the meaningful values.

<http://www.lse.ac.uk/methodology/tutorials/SPSS/describingCategorical.aspx> is a video which shows the working of value labels for a frequencies table and graph in SPSS.  This is similar to what we can do with our Describe > One Variable > Frequencies dialogue.

SPSS doesn't seem to explicitly have factor (categorical) columns as a type.  But a column with values 1, 3, 5, 99 could have value labels associated with each of these values.  The labels can then displayed in tables and graphs.

R does have the concept of factor columns.  They are stored as the numbers 1, 2, ... and can have a "label" associated with it.  This "label" could be actually numeric, so any column can be declared as a factor column - which is good.  But the "label" is stored as a string.  If you set the factor to be a number column again, then it takes the "label" by default.  So if, in the diamonds data frame, the column - "carat" is made into a factor, then go to the prepare > Column: Factor > Levels/Labels and you see that the first "level" is 0.2 and occurs 12 times.  there are 273 distinct values (levels) in this column and the highest level is 5.01 and occurs just once.  You could then make this back into a numeric column and you are back where you started.

The second column is cut and is already a factor and has 5 levels.  There the "labels" are not numeric.  If we currently make this into a number column, then all is missing!  We must change this!  We can (instead) go to the Prepare > Data Frame > Convert  and opt to convert the ordinals.  That is a bit better, but we have no a column with the numbers 1 to 5 and have lost the labels!  We must change this too!

To be continued! 

    
