# Getting started

It's not hard to run the *opengrid* code on your computer and start writing your own data analysis and visualization scripts. Just follow these steps below.

## Installation requirements

You need to install the following software and libraries. If it's not clear how to do this, we'll have to improve this wiki.

1. python 2.7 with the scientific python packages numpy, scipy, matplotlib and pandas.  Windows users can install [python(x,y)](#https://code.google.com/p/pythonxy/) which comes with these dependencies and includes ipython + ipython notebook. 
1. ipython with the ipython notebook
1. gspread (pip install gspread)
1. git (and a github account) (if on windows, you should install msysgit and then a git gui like tortoisegit)
1. clone the opengrid repo (https://github.com/opengridcc/opengrid) to your hard drive.   
1. check out the **develop branch**

## Obtaining the data

### Meta information

We have a google spreadsheet with the meta-information of each participating household.  This data is entered in a google form by the participants and can be accessed when the password to the opengrid google account is known. 

* obtain the file *og.txt* containing the passwords used in *opengrid*.  You can get this file by sending an email to roel or another opengrid developer.  Save this file in the */library* folder.
* install the gspread library: pip install gspread.
* in the */scripts* folder, run the script *cache_anonymous_houseprint.py*.  You can run this script by typing this in a command window or terminal: "python cache_anonymous_houseprint.py"


### Measurement data

On the *opengrid* server, we currently have a few jobs running that collect the monitoring data of all participants. This data is zipped and stored on a private webserver.  You can obtain this data as follows.

* get the file *og.txt* as mentioned above
* start an ipython notebook in the */scripts* subfolder of the *opengrid* codebase.  You can start a notebook by opening a command window or terminal in this folder and typing "ipython notebook".  A new window should open in your browser with a list of the notebooks available in the */scripts* folder
* click on the *Synchronize data* notebook 
* in the second cell, enter the path in which the data is to be saved
* run the notebook (in the menu: cell-->run all or type shift-enter in both cells to execute them)


## Running your first script

Now you're all set to run your first script. To be sure everything is working, try running one of the existing scripts, and then start hacking the code.  Do not forget that most scripts have a **Settings** section in one of the first cells where you can specify runtime options.  



