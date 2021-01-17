# ## Fio web viewer

This web applications allows to store, view and compare [fio](https://github.com/IMT-Atlantique-FIP2021/fiowebviewer/wiki/fio) results using a web interface. It is written in Python and is using Flask framework. Fio web viewer is released under modified BSD license. See license.

# How does it work?
Running fio with fio-webviewer.sh will create a temporary directory under /tmp/ with fio logs. These logs will be sent to the fiowebviewer when fio finishes.
The application processes and stores the fio logs and allows the user to view and compare different runs. fio runs will appear on the main page of the application in a list, it is possible to name selected runs and add tags to them.

# How to use it?
fio-webviewer.sh usage
To use fio-webviewer.sh, simply pass fio parameters as input arguments. webviewer and fio options are optional, fio job parameters are required to run. This script adds --group_reporting and --log_avg_msec=1000 by default to all jobs. If you want to override default aggregation set your own --log_avg_msec= with desired value in script arguments. To tag results in fiowebviewer, simply add --webviewer-tag=example or --webviewer-tag example. If there is no --webviewer-tag= present, result will still be taged using only hostname (<hostname>).

# Web interface
Web interface has fio results listed on the main page with their name and with tags. The user is able to click on a particular fio run to view their details including plots for aggregated jobs, fio command line arguments and summary about the particular run.

# Main page:

Fio web viewer index page

The data granularity on the plots is automatically scaled. User is able to zoom the plots.

# Result page:

Fio web viewer result page

The user can select several fio runs and click the Compare button. The comparison page will be displayed, where the summary of compared and aggregated runs is displayed on the same plots.

# Compare page:

Fio web viewer comparision page

Installation