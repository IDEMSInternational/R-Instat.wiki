

## Contents  
>Getting Setup    
>Using VB.Net – your first dialog.    
>Adding Controls to a dialog.    
>Adding Code to the dialog.    
>Key Principles – code repetition and consistency    
>Testing your dialog     

## Getting Setup
To setup for R-Instat development, you need the following on your laptop:
 
1. R (must be the latest version), which you could download from https://cran.r-project.org/
2. RStudio, which you could download from https://www.rstudio.com/products/rstudio/download/
3. Visual Studio Community 2022 (https://visualstudio.microsoft.com/vs/) The download file is small but the installation process requires continuous internet access to the end.    
4. Once the small installer has downloaded, navigate to where it has been downloaded and run it.   
5. You will see a similar dialog to the one below. It will download the necessary files for installation  
   
|Figure 1: Installation|  
|--------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/vs_setup_bootstrapper_zMjRBAyFsd.png)|   
6.	After all the files are downloaded, another dialog similar to the one below will pop up. Please check **.NET desktop development** and at the bottom select **Download then install** (the highlighted ones) and click install.  
  
|Figure2: .NET Desktop Development|  
|---------------------|    
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/setup_net.png)|    
 
7.	Create a GitHub account if you don’t have one already at https://github.com/  
  
8. 	Log in to your GitHub account and create your own fork of the R-Instat project at: https://github.com/africanmathsinitiative/R-Instat by clicking the fork button on your top right and selecting your account.  

9. Create a local copy of the R-Instat project on your machine (Cloning). To Clone follow this procedure: -   
a)	Open your remote repository from https://github.com/yourusername/R-Instat. You will see an interface similar to the one below.  
b)	Click on the green Clone or download button on the right. A small box appears below it.   
c)	Copy the URL to your repository.   

|Figure 3: Cloning|  
|-----------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/clone.jpg)|  

10. From your start menu, open Visual Studio. You will find an interface like the one below. On the right side of the screen, click on **Clone a repository**. It will open a window as shown in below in Figure 5. Paste the link you copied from github to **Repository location**. Then Click **clone**. This will take some time.

|Figure 4: Visual Studio Interface|  
|------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/vb.jpg)|

|Figure 5: Clone a repository|  
|-----------------------|    
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Fig%205.jpg)|

11. You will also need to download the R packages used in R-Instat.
a) Download R Tools44: https://cran.r-project.org/bin/windows/Rtools/rtools44/files/rtools44-6459-6401.exe

b) Open `R-Instat\instat\static\InstatObject\R\install_packages.R` in RStudio and run everything in this file.


12. Once the Cloning is done, and the above packages installed in R Studio, Visual studio opens with a branch called master at the bottom right corner. At the top, Click the Start button to run R-Instat for the first time.

## Installing Package System.Data.SQLite

**Note from Lloyd 07/10/22**
TODO: This section needs updating. If you install SQLite manually, then ensure that you install version 1.0.113, not a later version.

After pulling changes from R-Instat master into your branch during testing process, something pops up that will not allow you to proceed with the process. This bug appears when you start R-Instat.See the figure below;      

|Figure 6: Bug produced before installing Package System.Data.SQLite|        
|----------------------|      
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/dll_bug.PNG)|      

To install this package, open visual studio and then click on **Tools >NuGet Package Manager>Package Manager Console** as shown in the figure below;  

|Figure 7: Installation Process|  
|------------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/installation.PNG)|  

After that now type **Install-Package System.Data.SQLite** as highlighted below and Enter. The screen will remain dormant for a while before the installation process begins, just give it time.

|Figure 8: Install-Package System.Data.SQLite|  
|-------------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Highlight.PNG)|  

## Using VB.Net - Creating a new Branch and Opening Existing dialog

Most often, your first task will include adding a small feature or making a minor change in an existing dialog. 
Since Visual Studio starts with a **master** branch, it is important that you always create a new branch, based on the **master**, to work on for every issue. 
1. Click on master, at the Bottom Right. On the opened tab select **New Branch**, a create new branch window opens. Type in **your new branch name**, confirm its **Based on Master and the checkout branch checkbox is checked**, as in the figure below. Then click Create. Notice the new branch name at the Bottom Right, where you previously had master.

2. Once done you need to open the existing dialog. Most of R-Instat file names correspond to the actual name of the dialog. In this case, Open the Solution Explorer tab. Use the search bar to search the name of the dialog file. 

3. However, in some instances the file names are totally different from the dialog names. The best approach is to know in which Menu it is located, then in the Solution Explorer search for **frmMain**, then navigate to the corresponding menustrip item, and double click on it. 

4. It opens the location where the dialog is linked in the .vb file. Get the name, and use it to search in the Solution Explorer to open the dialog.

5. Before working on the dialog, go through the Next Topic to understand how the R-Instat dialogs are structured and how to add in features.


##  Using VB.Net – your first dialog.  
In R-Instat, we use modal dialog boxes (Windows Forms) as a way of interacting with the user to retrieve information. Below are examples of dialog boxes in R-Instat. The main controls of our dialogs include a Selector, Receiver (Single or Multiple), and the Base Buttons. Other controls are added as needed.  
The selector contains available variables (or other objects e.g. graphs) from a data frame. Receivers indicate the selected variable for use in the analysis.  

|Figure 14: Components of a dialog|  
|----------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/dialog.JPG)|  

Now, let’s look at how to create your first dialog.   
1.	Open Visual Studio and load up the Instat project. From the **Project** menu, click **Add Windows Form** and give it an appropriate name from the dialog that appears. All our dialogs start with the prefix dlg. For our case, let’s call our dialog **dlgSummaryTest** and click **Add**.   

|Figure 15: Creating a dialog|  
|-----------------|   
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Firstdlg.jpg)|  


|Figure 16: Naming a dialog|  
|--------------------------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Summarydlg.jpg)|  

2.	From the design view of the form which appears, as shown below, go to the **Properties** window which is on your bottom right, and change the following properties:   
a)	FormBorderStyle to FixedToolWindow  
b)	Maximizebox to False  
c)	Minimizebox to False  
d)	Text to an appropriate dialog name, in this case, I will call it “Summary Test”  
e)	Start Position to CenterScreen   

|Figu 17: Setting the properties of a dialog|  
|-----------------------|
![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Properties.JPG)  

Currently, we have an empty dialog with no controls on it. Let’s look at how to add controls to the dialog.   

 ## Adding Controls to a dialog.  
In our dlgSummaryTest, we will need the dialog to have simply a selector, a receiver, and the base buttons. The dialog will run a simple command: calculating the summary of an individual column, hence we need a single receiver.   

To add controls on the dialog;-  

1.	Scroll through the toolbox, find the required control (in our case we need ucrSelectorByDataFrameAddRemove). Drag and drop the control on the desired position on the dialog.  Select the control, and on the properties window change the name property to **ucrSummaryTestSelector**. Do the same for the single receiver and call it **ucrSummaryTestReceiver** and base buttons. Our base buttons always have the name **ucrBase**.   
2.	On top of the ucrSummaryTestReceiver, add a control from the toolbar called Label by dragging it in the same way. Change its Name property to **lblSelectedColumn** and the Text property to “Selected Column” (the value of text property is what the user will see on the control). Naming conventions for VB.NET controls may be found here which we mostly follow:-  https://msdn.microsoft.com/en-us/library/aa263493(v=vs.60).aspx  
3.	You should now have a dialog looking like this  

|Figure 18: A dialog with controls|  
|-------------------|   
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/dlgWitcontrls.jpg)| 

4. The naming convention in R-Instat for most of the common VB.NET controls which we mostly follow are as below:
 
*  Receiver - ucrReceiverName or ucrNameReceiver
*  Selector - ucrSelectorName or ucrNameSelector
*  Checkbox - ucrChkName
*  Save Control - ucrSaveName
*  Base Control - ucrBase
*  Label - lblName
*  Input TextBox - ucrInputName
*  Dropdown Input combobox - ucrInputName
*  Nud - ucrNudName
*  Command Button - cmdName
*  Radio button - rdoName
*  Panel - ucrPnlName
*  Group - grpName
*  Grid - grdName
*  TabPage - tbpName
*  Dialog - dlgName
*  Sub Dialog - sdgName

## Adding Code to the dialog.   
Once we have the design of our dialog created, we need to add functionality to it and the controls we’ve added. We can do this by adding code to the dialog to do what we want. 

For our example we need our dialog to be able to give us a summary of a single column by using the **summary()** function in R. So how do we do this?

To add code to a dialog, double click on the dialog or press F7 or Go to View (top menu) and select Code to view its code.  This opens the code editor with these lines. In VB.NET we use subroutines to do “things” when events happen. The below code is a subroutine called **dlgSummaryTest_Load** which handles the event **Load**. This means that any code inside this subroutine will be executed when the dialog Summary Test loads i.e. when the Load event happens. 

```r
``Public Class dlgSummaryTest  
     `Private Sub dlgSummaryTest_Load(sender As Object, e As EventArgs) Handles MyBase.Load  
`Any code inside here will be run when the dialog loads  
   `End Sub  
 `End Class 
```

 
Below is the code for our dialog which makes the dialog functional. 

|Figure 19: Adding Code to Dialog|
|----------------------------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/summarytest2.PNG)|  


First, you need to add the code below which is the license for our open source project. Make sure to add the rest of the code as well to make the dialog functional. See explanations in the comments above the code.

```vbnet
'R- Instat
'Copyright (C) 2015-2017
'
'This program is free software: you can redistribute it and/or modify
'it under the terms of the GNU General Public License as published by
'the Free Software Foundation, either version 3 of the License, or
'(at your option) any later version.
'
'This program is distributed in the hope that it will be useful,
'but WITHOUT ANY WARRANTY; without even the implied warranty of
'MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
'GNU General Public License for more details.
'
'You should have received a copy of the GNU General Public License 
'along with this program.  If not, see <http://www.gnu.org/licenses/>.
Public Class dlgSummaryTest
    'We define a Boolean to know if the dialog is opening for the first time
    Private bFirstLoad As Boolean = True
    'We define a Boolean to know if the dialog is being reset
    Private bReset As Boolean = True
    'We define an object of class RFunction which is a VB.NET class defined to represent an R function 
    'that a dialog will run
    Private clsSummaryFunction As New RFunction
 
    Private Sub dlgSummaryTest_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        'On first load we initialise the dialog
        If bFirstLoad Then
            InitialiseDialog()
            bFirstLoad = False
        'If resetting, we set the defaults
        If bReset Then
            SetDefaults()
        End If
        'We always set the R code for the controls. This sub updates the values of the dialog controls so
        'that they in sync with the values in the RFunction.
        SetRCodeForControls(bReset)
        bReset = False
        'We always translate the dialog in case the language has been changed
        autoTranslate(Me)
        'We finally test and set the Ok button to be enabled or disabled.
        TestOkEnabled()
    End Sub
 
    'This sub sets initial values for the controls on the dialog
    Private Sub InitialiseDialog()
        'Sets the R parameter linked to this control.
        'In this case, the receiver will contain the variable to summarise. In the R command `summary` 
        'the parameter of the object to summarise is called `object`
        'Therefore, we set the parameter of the receiver as a New RParameter object with name `object`. 
        'The 0 is the position of the parameter in the R function, with the first parameter being 0.
        ucrSummaryTestReceiver.SetParameter(New RParameter("object", 0))
        'Sets the type of information we want from the receiver to be passed to R. The `IsRFunction` 
        'indicates that the parameter should be the column of data with name as in the receiver. The
        'alternative is `IsString` which will just pass the text displayed in the receiver.
        ucrSummaryTestReceiver.SetParameterIsRFunction()

        'Links the selector to the receiver
        ucrSummaryTestReceiver.Selector = ucrSummaryTestSelector 
        'Sets the receiver as the current receiver, ready to accept variables
        ucrSummaryTestReceiver.SetMeAsReceiver()

        'Sets the help page ID for the dialog
        'We don’t know this yet for our dialog so we comment out the line
        'ucrBaseDescribeOneVar.iHelpTopicID =

        'This sets the type of output for our function that will be displayed in the output window. 
        '2 indicates that there will be text output.
        'clsRsyntax manages the R script that the dialog will run.
        ucrBase.clsRsyntax.iCallType = 2
   End Sub

    'This sub sets the defaults for the function the dialog runs
    Private Sub SetDefaults()
        'Resets the summary function so that all previous information is cleared
        clsSummaryFunction = New RFunction        
        'Resets the selector so that the current data frame in the spreadsheet is selected by default.
        ucrSummaryTestSelector.Reset()

        'Sets the name of the R command for our function.
        clsSummaryFunction.SetRCommand("summary")
        'Adds any default parameters to our function.
        'This is adding: `maxsum = 7, na.rm = FALSE` to our function.
        clsSummaryFunction.AddParameter("maxsum", 7, iPosition:=1)
        clsSummaryFunction.AddParameter("na.rm", "FALSE", iPosition:=2)

        'Sets the main (base) R command of the R syntax, meaning that clsSummaryFunction is the 
        'main function this dialog will run.
        ucrBaseDescribeOneVar.clsRsyntax.SetBaseRFunction(clsSummaryFunction)
    End Sub

    'The links the controls on the dialog to the RFunctions the dialog will run. During the linking 
    'process, the controls will read the RFunction that it has been assigned and update its value based 
    'on the value so that the RFunctions stored in the dialog are in sync with the values the control 
    'displays on the dialog to the user.
    'In this example, we only have one control which links to a parameter in the function.
    Private Sub SetRCodeForControls(bReset As Boolean)
        ucrSummaryTestReceiver.SetRCode(clsSummaryFunction, bReset)
    End Sub

    'Enables/disables Ok depending on whether the required information is complete on the dialog.
    'In our example, if the receiver is not empty, Ok can be clicked.
    Private Sub TestOkEnabled()
        If ucrSummaryTestReceiver.IsEmpty Then
            ucrBase.OKEnabled(False)
        Else
            ucrBase.OKEnabled(True)
        End If
    End Sub

    'This handles the ClickReset event of ucrBase, which is triggered when the Reset button is clicked. 
    'Here we set the defaults, set the R code for the controls and run TestOKEnabled().
    Private Sub ucrBase_ClickReset(sender As Object, e As EventArgs) Handles ucrBase.ClickReset
        SetDefaults()
        SetRCodeForControls(True)
        TestOKEnabled()
    End Sub

    'This handles the ControlContentsChanged event of ucrSummaryTestReceiver. This event is triggered 
    'when the contents of the receiver control changes in any way. Which is why it is necessary to run 
    'TestOKEnabled() on this event.
    Private Sub Controls_ControlContentsChanged(ucrChangedControl As ucrCore) Handles ucrSummaryTestReceiver.ControlContentsChanged
        TestOKEnabled()
    End Sub
End Class
```

## Key Principles – Code Repetition and Consistency
Where possible we do not repeat code but instead re-use code. When the same code is needed more than once, it is usually sensible for it to be in its own sub routine - e.g. setting the defaults is done when loading the first time and when clicking reset, hence it goes in its own sub called **SetDefaults()**.

The dialog you just created contains relatively little code, considering it is doing a number of tasks, from running an R command, allowing the controls to update/be updated from the R code and passing an R command to run in R and display some output. This is because most of these tasks are in the code of the user controls. Firstly, this reduces code repetition since less code is repeated on each dialog, and secondly, it ensures the software is consistent since the user controls look and behave the same way on every dialog. Although the dialog code is short, you should understand the general system behind the controls to be able to use them properly, once you understand this, even complex dialogs become simple to create.

Most of the sub routines defined here you will find in almost every dialog. Almost all dialogs have:

a) **InitialiseDialog**- this sub sets initial values for the dialog and controls. This should include values that will not change on the dialog as this sub is only run the first time the dialog loads.

b) **SetDefaults** - This sets the defaults for the (R) functions used in the dialog. This is run when the dialog first loads and when it is reset.

c) **SetRCodeForControls** – This links the controls on the dialog to the RFunctions. During the linking, the controls will read its RFunction and update its value to be in sync with the R code. Once the controls are linked to the code, when the value of the control changes, it will update the RFunction it is linked to.

d) **TestOkEnabled** – This sub checks whether the user has set the required information for the dialog to run and if so the Ok button is enabled, otherwise it is disabled. This runs when the value of any required control changes.

e) **autoTranslate(Me)** – Me refers to the dialog itself and the autotranslate sub takes all the controls in Me (the dialog) and translates any display text to the chosen language.

## Testing your dialog
To be able to test if your new dialog works, it needs to be accessible from R-Instat’s menu. We will add a temporary menu item to access the dialog.
1. Open frmMain which is the main form that loads when R-Instat opens. You should see the R-Instat menu at the top of the form.

2. Click on Describe to see the menu items and then click at the bottom of the menu to add a new item. Write “Summary test” for the new item and click enter.

3. Double click on the new item and this should open the code for the form with a sub for the Click event of the new item already created.

4. In this sub write dlgSummaryTest.ShowDialog(). This will show our new dialog when the menu item is clicked.

Now you can run the project by clicking Start in the Visual Studio toolbar.

Load some data and test out your new dialog to see if it works!

If it doesn’t work, go back to the example code above and compare it to your dialog code to check for differences.

If it works, then now look at the R code in the output window. 

If you are familiar with R, then you will see that some of it looks like standard R code, like the summary(...) line. And some is not standard R, like the first line which includes the *InstatDataObject* part.  This is because R-Instat stores all the data, metadata and objects used in a session in an *InstatDataObject*, a class we created in R to store the data in a way R-Instat can easily access. Hence, before running any standard R commands, we often have to extract the data we want from the *InstatDataObject*.

Notice also that the parameters *maxsum* and *na.rm* are fixed at 7 and FALSE. But what if the user wants to change these? We could have added a numeric input control for specifying *maxsum* and a checkbox for *na.rm*. This is what we did in the real dialog for summary, *dlgDescribeOneVariable*. If you find this in the project and you will see the extra controls on the design, and looking at the code you will see some similar code to our example above, but with more code for other options that are available on the dialog. A good exercise would now be to look at this code and try to understand everything that it does.

## Testing work done by other developers  
Every developer is assigned programming tasks. Once they have made all required changes to the software, they carry out the following processes;  
1.	They commit the changes   
2.	They push the changes   
3.	They open a Pull Request so that it can be merged into the master 

You can view the list of open R-Instat Pull requests here - https://github.com/africanmathsinitiative/R-Instat/pulls. Each of these pull requests includes some changes to the software that need to be checked/reviewed before they are merged into the master.   

Here we outline the steps for reviewing a pull request (PR) that introduces or updates a dialog in R-Instat. We describe how to test the dialog functionality and submit a review on GitHub.

### 1. Understand the Purpose of the PR

- Navigate to the PR on GitHub. Read the description to understand what issue or feature the PR addresses. Identify what the dialog is meant to fix or improve.

### 2. Access the Command Line Instructions

- Scroll down the PR page. Click **“View command line instructions.”**
- A box will appear with two steps. Click the copy icon next to **Step 1**.

###  3. Switch to the PR Branch in Visual Studio

- Open **Visual Studio**. Go to the **Git** menu and select **“Open in Command Prompt.”**
- Paste the copied command (Ctrl+V) into the prompt. This will switch to the branch associated with the PR.
- If the branch already exists locally, you may need to switch manually.

### 4. Fetch the Latest Changes

- After switching branches, press **Enter** to fetch the latest updates. This ensures you are testing the most recent version of the dialog.

###  5. Test the Dialog in R-Instat

- Click **Start** in Visual Basic (VB) to launch R-Instat.
- In R-Instat:
  - Check if the issue has been resolved.
  - Confirm that the dialog appears and functions correctly.
  - Ensure the layout and behavior meet expectations.

###  6. Submit Your Review on GitHub

- Return to the PR page on GitHub.
- Click **“Files Changed”**, then select **“Review Changes.”**
- Choose one of the following options:
  -  **Comment** – Leave feedback without approving or rejecting.
  -  **Approve** – Confirm that everything works as expected.
  -  **Request Changes** – Flag issues that need to be addressed.
- Add a comment summarizing your findings.
- Click **Submit Review**.

###  7. Important Guidelines for AI Use

Many developers now use several AI tools to check their code, notably Gemini_code_assit. This practice is a positive one, as it can provide optimal suggestions and make software maintenance easier. However, developers should use it as one step in their process, not as the final step. 

Developers must verify all AI contributions themselves, ensure that these contributions are consistent with R-Instat's vb.Net coding system, and ensure that the contribution works. 
It is also important to clearly indicate which contributions come from AI.

If a developer believes that an AI suggestion might be good but is unsure or does not understand it, it would be wise to seek the opinion of another developer. This encourages knowledge sharing and promotes learning.

## Testing work done by other developers in Older Version Visual Studio 2019   
 
To get yourself set up to do the testing   
1.	Open your visual Studio 2019  
2.	From your visual studio, (Assuming you downloaded and installed GitHub Extension for Visual Studio), go to **View>Other Windows>Github**   
   
|Figure 9: Testing|    
|-----------------|      
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Testing.jpg)|   
3.	You should now see a new tab – Github-  on your left-hand side pane with Team Explorer and Solution Explorer.   

|Figure 10: Github Extension|  
|--------------------------|
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Extension.jpg)|   

4.	This tab now shows a list of Pull Requests that have been opened by the developers. This list corresponds to the PRs on - https://github.com/africanmathsinitiative/R-Instat/pulls.    
5.	For example, if I want to test the first PR on the list, which was opened by **Shadrack Kibet** – I need to double click on it.   
6.	The pane will load the changes made by Shadrack as shown below  

|Figure 11: Merging a pull request|  
|--------------------------------|  
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/pane.jpg)|  
7.	To pull the changes to your local machine, click on the link **Check out to pr/5858-enabled-summary**. This means that it will create a branch locally which will have these changes. If a dialog comes up saying there are changes in some files made outside of your solution, and asks to reload – Select **Reload All**.  
8.	Now a new branch has been created in your local machine with the changes from Shadrack. You can confirm this by clicking on the **Team Explorer then Branches**. You will realize there is a new branch with a name similar to Shadrack’s PR title. #  

|Figure 12: Creating a branch|  
|----------------------|   
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Branches.jpg)|  

9.	Now you are all set, click on start and test the changes made.   
10.	Once you are certain the changes work as required, Click on the GitHub tab again and click on the **Add a review** you can leave a review or a comment using the text box that appears as shown below. Three things you can do are – Comment only to just add a comment- Approve- Meaning the changes work okay and no bugs were found, Request changes- meaning the changes work but not as per the specifications, and so more changes are needed.  

|Figure 13: Adding a review|  
|------------------|
|![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Review.jpg)|   


### More Information for Developers
## Adding a new R package to R-Instat
### When to add a new R package
Adding a new R package requirement to R-Instat means users will have access to the functionalities of that package when they install R-Instat. However, it means increasing the size of the R-Instat installation, which can be significant depending on: the size of the package, the size of example data included, the number and size of dependencies of that package (which will also be included).

Generally an R package should be added when:
- A dialog needs to use a function from the package
- The package includes particularly interesting or useful example data sets which we would like users to have access to e.g. students or to be able to mention in an R-Instat tutorial document/video

In some rare cases we may wish to include an R package which satisfies neither of these but would be useful for users to have access to e.g. in the script window or in a half-way dialog where the package is not already explicitly mentioned. However, this should be done with caution and consider the benefits of adding this package for a potentially limited use case vs the increased installation size and dependencies created for all users. Note that users can also install their own R packages (with online access) from within R-Instat. Hence it may not be necessary to include the package as a dependency if the use case is small and the potential users will be able to install the R package themselves.

### How to add a new R package
To include a new R package add the package name to the file `instat\static\InstatObject\R\install_packages.R` in the variable `pkgs`. This defines the direct packages required in R-Instat. You do not need to include the dependencies of this package. This will be done automatically. Do not change any other part of this file.

Include this change as part of your pull request where the change is needed e.g. adding or editing a dialog. If the package is being added just for its datasets or other use, make a pull request with this change.

A separate process is required to make R-Instat check that this package exists on start up. One of the lead developers will make this change after you have added the package.

By default, R-Instat does not load each package into the R environment on start up. This prevents potential conflicts and reduces start up time. Instead, package names are referred to explicitly e.g. `dplyr::filter()`. In the rare case that you also need your package to be loaded on start up, you can include this in the `packs_to_load` variable defined in `instat\static\InstatObject\R\Rsetup.R`. You also need to include a comment in this section to explain why the package is required to be loaded on start up.

## Updating R Code for the IDEMS Packages(i.e databook etc)

* Attached is a document that explains how to update and test the R Code of the IDEMS customized packages used in R-Instat. 
* It shows how the code is organised in different GitHub repositories, how to set up R Studio to make changes, and how to edit functions in the Databook, instatClimatic, instatExtras and instatCalculations.
* It also guides you on how to document your changes, check for errors, and prepare your updates so they can be reviewed. 
* It is meant for anyone who wants to help improve R-Instat code and needs a clear, easy to follow process https://docs.google.com/document/d/1jVfN4tnRYgoIK4fK9ZIevuNMYhsqBMtoKbWISOTV2cM/edit?usp=sharing

## Translations

By default, the R-Instat user interface displays English language text. The Options dialog allows the user to change to a different language. Currently, the user can select English, French or Portuguese. This section describes how to maintain or improve the current translations. It also describes how to add a new language (e.g. Russian).

The R-Instat translation system consists of three main areas:

### The CrowdIn translation system
Please see [Translating R-Instat](https://github.com/africanmathsinitiative/R-Instat/wiki/Translating-R-Instat) for further details.

### Text positioning
Translated text may be longer than the original English text. This means that text is overwritten by (or overwrites) other user interface elements. Therefore, the user interface needs to be tested with the translations, and any positioning issues need to be resolved.
TODO

### Translation mechanism
This is the mechanism, used by all languages, that facilitates the switching and display of the different translations.
TODO


