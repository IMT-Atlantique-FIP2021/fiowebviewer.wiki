Welcome to the fiowebviewer wiki!

    
## Tips / Tricks
    
* **Create SQL database**
    
```shell
$ export FIOWEBVIEWER_SETTINGS=/home/ubuntu/fiowebviewer-dev/config.cfg
$ python3 create_tables.py
```

* **Launch app**

```shell
$ export FLASK_APP=fiowebviewer
$ export FIOWEBVIEWER_SETTINGS=/home/ubuntu/fiowebviewer-dev/config.cfg
$ twistd -n web --wsgi fiowebviewer.application
```

## FIO Usage

* WRITE TEST

```shell
$ ./fio-webviewer.sh --webviewer-tag FIO-WRITE --webviewer-name FIO-TESTING --name=randwrite --iodepth=1 --rw=randwrite --bs=4k --direct=0 --size=512M --numjobs=2 --runtime=240
```
* READ TEST

```shell
$ ./fio-webviewer.sh --webviewer-tag FIO-READ --webviewer-name FIO-TESTING --name=randread --iodepth=16 --rw=randread --bs=4k --direct=0 --size=512M --numjobs=4 --runtime=240
```
[Fio - Docs](https://docs.cloud.oracle.com/en-us/iaas/Content/Block/References/samplefiocommandslinux.htm)