## Downloading R-Instat
Download R-Instat from this link: http://www.r-instat.org/Download

R-Instat is currently a Windows only software for Windows 7 or later. Mac and Linux users could use R-Instat through a virtual Windows machines.

## R-Instat Prerequisites

R-Instat requires the following software to be installed:

1.  *.NET Framework* minimum version 4.5

2.  *R* minimum version 3.4.1

3.  *Rtools* minimum version 3.3.0

If you already have these software installed, the installer should detect them, otherwise it will install them automatically for you. No internet connection is required during the entire installation because they are all bundled in the installer.

## Step by step installation

1.  Browse to where you have saved the R-Instat installer

2.  **Right click** and then click **Open** to run it

3.  If the software determines that you are lacking any of the prerequisites mentioned above, it will prompt you to install them. Otherwise it will go straight to installing R-Instat (go to [step 15](#step15)). If prerequisites are missing, the following dialog box will appear. Click **Next** to continue.

| Fig. 1 Welcome Prerequisites |
| ------------------- |
| ![Welcome to the Prerequisites Steup Wizard](https://github.com/africanmathsinitiative/R-Instat/blob/master/docs/img/wiki/Installation-Guide/welcome-prerequisites.png) |

4.  The following dialog shows all the prerequisites that need to be
    installed. In the case displayed below, none of the prerequisites
    were detected so they have been checked to be installed. It is not
    recommended to change the default check boxes. Click **Next** to
    start installing the checked prerequisites.

| Fig. 2: Prerequisites Install |
| ------------------ |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/prerequisites%20install.png.png) |

### Installing Microsoft .NET Framework. 

5.  The installer will extract the Microsoft .NET Framework files to be
    installed. At the end of the procedure, a dialog will be displayed
    (see below). Check the **I have read and accept the licence terms**
    option, and then click **Install.** At the end of the installation,
    click on **Finish**. The installer will then start installing the
    next prerequisites if any, in our case: R for Windows 3.4.1

| Fig. 3: Net framework |
| --------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/netframework.png.png) |
### Installing R for Windows 3.4.1

6.  You will be first asked to choose the language you wish to use
    during the installation. Select your preferred language and then
    click **OK**

| Fig. 4: Language |
| -------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/language.png.png) |

7.  Click **Next** on the following dialog

| Fig.5: Welcome to R |
| -------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/welcometoR.png.png) |

8.  The following dialog then displays the license, which you accept by
    clicking **Next.**

| Fig. 6: R licence |
| ------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/Rlicence.png.png) |

9.  Then click **Next** again on the following dialog to accept the
    default path for R installation

| Fig. 7: R location |
| ------------ |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/Rlocation.png.png) |

10.  The subsequent dialog shows user installation options. Click
    **Next** without changing any settings as all the displayed
    components are necessary for R-Instat to run.
**Warning** : If you do not
    select all at this stage, R-Instat will not run.

| Fig. 8: Installation options |
| ------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/installationoptions.png.png) |

11.  On the Startup Options dialog, either accept defaults or choose to
    customise. We recommend accepting the defaults in most cases. Then
    click **Next**.

| Fig. 9: Startup |
| ------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/startup.png.png) |

12.  Again, we recommend leaving all the default settings on the Select
    Start Menu Folder dialog and clicking **Next**

| Fig. 10: Smart Menu |
| ---------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/smartmenu.png.png) |

13.  On the Select Additional Tasks dialog shown below, you can choose
    which shortcuts to create. **Save version number in registry** must
    be checked for R-Instat to run. Click **Next**. This will then run
    an installation of R for Windows 3.4.1, at the end of which you
    click on **Finish**. The installer will then proceed to installing
    the next prerequisite, if any: in our case, Rtools.

| Fig. 11: Additional tasks for R |
| ------------------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/additionaltasksforR.png.png) |

### Installing Rtools

14.  Just like in installing R, select the language you want to use.
    Click **Next** on all dialogs until you get to the Select Additional
    Tasks dialog where you need to check the **Edit the System PATH.**
    This is necessary to enable R-Instat to export data to Excel files.
    If **Edit the System PATH.** is not checked during installation,
    you will not be able to export data from R-Instat as an Excel file without reinstalling Rtools.

| Fig. 12: Additional tasks for R tools |
| ------------------------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/additionaltasksforRtools.png) |

All other dialogs displayed during the Rtools installation can remain
unchanged. We recommend leaving all defaults settings except the one
explained above. Then click on **Install** on the Ready to Install
dialog shown below. The installation of Rtools can take several
minutes. Once this is done, the R-Instat main installation will start
automatically.

| Fig. 13: Install R tools |
| ------------------------ |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/installRtools.png.png)|

### Installing R-Instat 

<a name="step15"></a>15.  The first dialog to be displayed will be a welcome dialog. Click
    > **Next** to proceed.

| Fig. 14: Welcome to R-Instat |
| ---------------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/04bd2d2a7d1249f9c31ce33d881acbb80867607a/wiki/Installation-Guide/welcometoR-instat.png.png) |

16.  On the Select Installation Folder dialog, we recommend leaving the
    default path and clicking **Next**.

| Fig.15: Select Installation |
| --------------------------- |
| ![](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Installation-Guide/selectinstallation.PNG) |


17.  Finally, click **Install** when you reach the Ready to Install
    dialog shown below. Click **Yes** if a pop up appears to allow the
    installation to proceed. Click on **Finish** after completion of the
    installation.

| Fig. 16: Install R-Instat |
| ------------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Installation-Guide/installR-Instat.png.png) |

After a successful installation, you should be able to see a new icon
on your desktop with the name R-Instat 0.4.5 as well as a folder named
R-Instat 0.4.5 from the main menu. There is another document which
shows how to get started running R-Instat for the first time!

## Running R-Instat for the first time

Once you have installed R-Instat, it is time to open it!

When R-Instat runs for the very first time, if you have not used R
before, or an updated version has been installed, you may see the message box asking, **“Would you like to use
a personal library instead?”.** Click **Yes** for the software to proceed
to install the required R packages onto your computer into a folder in
your documents.

If you do not see this message box (and no errors appear) then you can
assume the R packages installed correctly as it is likely you already
had the necessary folder structures.

| Fig. 17: Open R-Instat |
| ---------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Installation-Guide/openR-Instat.png.png) |

When any command is taking a bit longer to run (in this case installing
packages), you will see the “Sorry for the wait” dialog box (below),
just to let you know R-Instat is still running and hasn’t frozen.

| Fig. 18: Sorry Wait |
| ------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Installation-Guide/sorrywait.png.png) |

After clicking **Yes**, another message box may appear saying: “*Would you
like to create a personal library”*. Please click **Yes** again to allow
R to install packages to the specified folder.

| Fig. 19: Personal Lib |
| --------------------- |
| ![install](https://github.com/africanmathsinitiative/R-Instat-Help/blob/master/wiki/Installation-Guide/personallib.png.png) |

The very first time you use R-Instat this may take several minutes, as
many R packages will be installed. Please be patient! After your first
use, this will be much faster as packages will already be installed.

Once the waiting dialog has disappeared you are ready to start using
R-Instat!