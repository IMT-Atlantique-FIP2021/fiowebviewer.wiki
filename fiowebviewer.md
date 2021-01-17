# Fio web viewer

This web applications allows to store, view and compare [fio](https://github.com/IMT-Atlantique-FIP2021/fiowebviewer/wiki/fio) results using a web interface. It is written in Python and is using Flask framework. Fio web viewer is released under modified BSD license. See license.

# How does it work?
Running fio with fio-webviewer.sh will create a temporary directory under /tmp/ with fio logs. These logs will be sent to the fiowebviewer when fio finishes.
The application processes and stores the fio logs and allows the user to view and compare different runs. fio runs will appear on the main page of the application in a list, it is possible to name selected runs and add tags to them.

![](https://github.com/IMT-Atlantique-FIP2021/fiowebviewer/blob/master/docs/static/images/FIO-Page-2.png)

# Installation

## Installing FIO

## Installing Fiowebviewer

# Running the Fiowebviewer server

# How to use

To use `fio-webviewer.sh`, simply pass fio parameters as input arguments. webviewer and fio options are optional, fio job parameters are required to run. This script adds --group_reporting and --log_avg_msec=1000 by default to all jobs. 
If you want to override default aggregation set your own values in the arguments. 
To tag results in fiowebviewer, simply add --webviewer-tag=example or --webviewer-tag example. If there is no --webviewer-tag= present, result will still be taged using only hostname (<hostname>).

## Example of use

I am running fiowebviewer on my local machine, 

`./fio-webviewer.sh --webviewer-tag FIO-READ-WRITE --webviewer-name FIO-TESTRW --name=randwrite --iodepth=1 --rw=randwrite --bs=4k --direct=0 --size=512M --numjobs=2 --runtime=240 --output=~/fioviewer/test.txt`

To use 