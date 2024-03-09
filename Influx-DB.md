InfluxDB is a time-series database for tracking real-time data from operations monitoring, sensors, etc.

1. To install Influx-DB follow [this](https://docs.influxdata.com/influxdb/v2.7/install/) procedure.
2. To instal Influc-CLI follow [this](https://docs.influxdata.com/influxdb/v2.7/tools/influx-cli/) procedure. This allows you to _interact with and manage your InfluxDB instance. Write and query data, generate InfluxDB templates, export data, and more_.

To install InfluxDB on the GPVM of our insterest we need to use one of the three known methods for installing packages on SLF7 (Scientific Linux 7):
* Default package.
* Updated package versions from red hat software collections.
* .rpm from a products website. This is probably the easiest solution.

All these three processes are installed with `yum` command (yellowdow updater, modified). SLF7 has an old kernel and packages.  It is selected to be stable.  You need to find the version you need. When you are issuing system commands (like yum) don't activate a python environment.  You want the system tools to use the system python version.

By the time this instructions are being written, InfluxDB is already present on the redhat repo located in `/etc/yum.repos.d`. 

```bash
yum install influxdb
```
<img width="1180" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/9ffced33-a4aa-47bf-8f54-f5b9098af47b">

(FOR ALMA LINUX 9) In this case we first need to download it. To do this we only copy the script on the Red Hat & CentOS section [here](https://docs.influxdata.com/influxdb/v1/introduction/install/?t=Red+Hat+%26amp%3B+CentOS). 

To see it first you need to display all the available versions using:

```bash
yum provides influxdb
```
Then you choose the one you want to install and do:

```bash
sudo yum install influxdb-1.8.10-1.x86_64
```

Now we need to start InfluxDB on the server. To do this we need to be root user. If you are just type `ksu` and you get root privileges as root user. Then, to start InfluxDB do:

```bash
systemctl enable influxd
systemctl start influxd
```

You can also check the status of the server by:

```bash
systemctl status influxd
```

## Important concepts:
* **Bucket:** Named location where the time-series database is stored. It is defined to be a database + retention policy. A bucket looks like this:

![image](https://github.com/rvizarreta/Mx2_Detector/assets/34606228/f9a00ef0-7542-4e95-8487-be6319d53508)

* **Timestamp:** All data stored has a timestamp registered too.
* **Measurement:** Measurement name (always a string!). It acts as a container of tags, fields, and timestamps. Make sure you use a measurement name that describes your data for simplicity. In the bucket above, census indicates that the data stores the number of bees and ants.
* **Field:** Contains __field_ and __value_ columns. The former represent the name of the field and the later its value.
* **Tags:** Additional information stored as strings and metadata.

## Basic commands for V1:
The last version of InfluxDB allows you to use a UI interface to create and manage buckets. Because that is out of the scope of our desired implementation, we will focus only on the basic shell commands as explained [here](https://www.youtube.com/watch?v=Vq4cDIdz_M8) for InfluxDB version 1. 

To open the InfluxDB shell (assuming you already started a influxDB session using `Influxd`):

```bash
influx 
```

Show buckets (databases):
```bash
show databases
```

Show measurements (tables):
```bash
show measurements
```

Use bucket (database) named 'datatest':
```bash
use datatest
```

Insert measurement, field, and value:
```bash
insert cpu,host=node1 value=10
insert cpu,host=node2 value=20
insert cpu,host=node3 value=15
```

See all elements from cpu:
```bash
select * from cpu
```

Drop measurements from 'table' cpu:
```bash
drop measurement cpu
```

Select with filter
```bash
select * from cpu where host='node 2'
select * from cpu where time >= now() - 5m
```
To make a backup of a database to influx you just need to do:
```bash
influxd backup -database module1_mpod1 /home/acd/acdcs/SlowControls2x2/DataLake/
```


