CC: Instructors & Helpers

BCC: Participants

SUBJECT: 
Welcome: Introduction to R & Data (<MONTH> <DATE>)

Hello there!

You have registered for the course ‘Introduction to R & Data’ on **<DAY>, <MONTH> <DATE>**. We’re looking forward to meeting you online, via Microsoft Teams, through which we hope you can enjoy the course from the comfort of your homes or workplaces.
 
Please read this email carefully, and ahead of time, so you have sufficient time to prepare before the workshop.

**Time**
We will **start the course at 09:30 am**, but the meeting will open at 09:00 am (in case you have difficulties with software installation). The afternoon session* will start at approximately 13:00 pm, and we aim to be done by 17:00 pm. 
 
**About the workshop**
You have probably already worked with R, but even if you have not: don't worry, the course will start at the very beginning*. However, we would like to hit the ground running, and in order to do that, you need to ensure the following is installed on your computer.
 
**Installation requirements**
For the course (and beyond…), you will need three things:
•	R (the language itself)
•	RStudio (the program we will use to write in R)
•	tidyverse (the packages in R we will introduce you to, and work with for most of the course).

At the bottom of this email, you will find instructions on how to install them. **Please read and execute these carefully **prior to the workshop. If you run into trouble with any of these instructions, please ask for help from the internet, your colleagues, or by contacting the instructors Neha Moopen ([n.moopen@uu.nl](mailto:n.moopen@uu.nl)) or Jacques Flores ([j.p.flores@uu.nl](mailto:j.p.flores@uu.nl)).
 
_Please note the following as well:_

**Microsoft Teams**
To participate online, you will need the **Microsoft Teams** App installed. You all will receive an invitation to join the **Intro to R & Data - Utrecht University** MS Teams environment. In that Teams group, you will find a **General** channel and a channel named **Introduction to R and Data – <MONTH> <DATE>**. Within the latter channel, you will find the scheduled meeting under the Posts tab. If you have not received an invitation today, please contact Neha Moopen ([n.moopen@uu.nl](mailto:n.moopen@uu.nl)). 

**Please ensure that you use the same computer for RStudio and MS Teams.** This is because an instructor will get into a one-on-one call with you, when you run into issues. During these troubleshooting calls, we will require you to share your screen so we can see what your issues are.
  
**After the course…**
We hope this workshop is only the beginning of your R journey! If you need some help along the way, you have several options available at the university:
•	Our [Walk-in hours for research data & software](https://www.uu.nl/en/research/research-data-management/walk-in-hours-workshops/walk-in-hours-research-data-software), every Monday from 15:00 to 17:00
•	The [Programming Café](https://www.uu.nl/en/research/research-data-management/walk-in-hours-workshops/programming-cafe). which will usually take place on the last Wednesday of every month.
•	Staff from RDM Support who are an email away via [info.rdm@uu.nl](mailto:info.rdm@uu.nl)  
•	The [UU/UMCU Programming Community](https://teams.microsoft.com/l/channel/19:1391ffcaa5b74ad7b12744cf14c762a1@thread.tacv2/General?groupId=93a4d592-ab88-44ee-bfc6-d29863de17cb&tenantId=d72758a0-a446-4e0f-a0aa-4bf95a4a10e7) on MS Teams.

We look forward to seeing you at the workshop!
 
Best,
 
Your instructors:
<NAMES>
Research Data Management Support 
 
________________________________________

* The first half of our workshop will be about variables, vectors, data frames, indexing, for-loops, if-statements, and functions. We find that even more experienced users are often happy with a refresher, but if you feel comfortable enough with base R by now, feel free to join us only for the afternoon session on data analysis with tidyverse. Please let us know if you plan to skip the morning session!
 
**Installation instructions for R and Rstudio (do this first before installing tidyverse):**
R and RStudio on a personal laptop (i.e. with administrator rights)
1. Install R from https://cran.rstudio.com/
2. Install RStudio from https://www.rstudio.com/products/rstudio/download/#download (if you are unsure about which link to click, you should probably use the top list with "installers". From that, choose the installer for your operating system.)
 
**R and Rstudio on a Utrecht University laptop**
1. Open Software Center
2. Install “R for Windows”
 
**_Installing R packages on a Utrecht University laptop can be hard. This is because R packages are installed on a so-called 'mounted' drive. This causes problems with the performance. Check the installation:_**
3. Open RStudio
4. Look for a window that says "console" (probably bottom left of your screen).
5. Write the following line of code in your console: .libPaths()
6. Hit ‘enter’.

_**If the resulting path is a local address (e.g. starting with C:/), you are fine and can skip the next few steps. If it starts with // you are installing packages on a mounted drive. This will affect the performance, so you will want to correct that:**_
7. Create a folder R-packages on a local drive.
8. Copy the location to that drive. For example: C:/Users/User/R-packages
9. Run the following line of code in the console: file.edit(file.path("~", ".Rprofile"))
10. RStudio now opens an editor window.
11. Paste .libPaths("C:/Users/User/R-packages") (or whatever path you copied in 8.) in the editor, and save the file.
12. Restart your R session.
13. At the window on the bottom right of your screen, select the tab "packages"
14. Click on “install”. A window opens. In this window, is Install to library pointing to C:/Users/User/R-packages? (or whatever path you copied in 8.).
 
**Installing Tidyverse via Rstudio**
1. open Rstudio.
2. Look for a window that says "console" (probably bottom left of your screen).
3. In the console, type: install.packages("tidyverse")
4. hit 'enter'.

OR

1. Open Rstudio.
2. At the window on the bottom right of your screen, select the tab "packages"
3. Click "install" and type "tidyverse" in the box.
4. Make sure the checkbox marked "install dependencies" is checked, and click "install".
 
The tidyverse installation might take a while, just let it run. If it asks you something, say 'Yes', unless it looks particularly outlandish.
If you want to check your tidyverse installation, find the 'Console' window, and type:
 
library(tidyverse)
 
Then hit 'enter'.
 
You should see something that looks like this:
 
── Attaching packages ────────────────────────────────────────────────tidyverse 1.2.1 ──
✔ ggplot2 2.2.1     ✔ purrr   0.2.5
✔ tibble  1.4.2     ✔ dplyr   0.7.4
✔ tidyr   0.8.1     ✔ stringr 1.2.0
✔ readr   1.1.1     ✔ forcats 0.3.0
── Conflicts ────────────────────────────────────────────────tidyverse_conflicts() ──
✖ dplyr::filter() masks stats::filter()
✖ dplyr::lag()    masks stats::lag()
 
Congrats, you are good to go!