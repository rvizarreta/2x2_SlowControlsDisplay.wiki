Open-source interactive analytics and interactive visualization web application that provides charts, graphs, and alerts when connected to data sources. World’s most popular technology.

**Features:**
* _Visualize:_ Visualization options to help you understand your data. 
* _Alert:_ Define thresholds visually and get notified by slack. 
* _Unify:_ Support many databases that can be mixed in the same dashboard. 
* _Open source:_ Backed constantly.
 * _Extend:_ Many of dashboards and plugins available. 
* _Collaboration:_ Share options available.

To install Grafana on the GPVM of our insterest we need to use one of the three known methods for installing packages on SLF7 (Scientific Linux 7):
* Default package.
* Updated package versions from red hat software collections.
* .rpm from a products website. This is probably the easiest solution.

All these three processes are installed with `yum` command (yellowdow updater, modified). SLF7 has an old kernel and packages.  It is selected to be stable.  You need to find the version you need. When you are issuing system commands (like yum) don't activate a python environment.  You want the system tools to use the system python version.

By the time this instructions are being written, Grafana is already present on the redhat repo located in `/etc/yum.repos.d`. 

```bash
yum install grafana
```
<img width="1075" alt="image" src="https://github.com/rvizarreta/2x2_SlowControlsDisplay/assets/34606228/a1cf2a96-2514-4452-9d7c-b0000a5328ac">

(FOR ALMA LINUX 9) In this case we can install it on a similar way because it is available via yum. To see it first you need to display all the available versions using:

```bash
yum provides grafana
```
Then you choose the one you want to install and do:

```bash
sudo yum install grafana-9.2.10-7.el9_3.alma.1.x86_64
```

Now we need to start Grafana on the server. To do this we need to be root user. If you are just type `ksu` and you get root privileges as root user. Then, to start Grafana do:

```bash
systemctl enable grafana-server
systemctl start grafana-server
```

You can also check the status of the server by:

```bash
systemctl status grafana-server
```

That's it! Now just open a [noVNC browser](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Connect-to-ArgonCube-noVNC) and use port 3000 to access to the login page:

<img width="300" alt="image" src="https://github.com/rvizarreta/PhD_HEP_Repo/assets/34606228/6fa13383-f870-4299-b364-83967bf942f5">

Grafana uses _admin_ as default username and argoncube as password.

Now, in order to start using all the tools from Grafana, we need to have a datasource such as [InfluxDB](https://github.com/rvizarreta/2x2_SlowControlsDisplay/wiki/Influx-DB) or Prometheus.

### Embed Display with iFrame

From: https://community.grafana.com/t/dashboard-using-iframe-not-opening-in-web-broweser-window/19304

It is possible to embed your Grafana plot on an external website (i.e. your slow controls GUI). To do this you need to ksu and go to the `/etc/grafana/grafana.ini` file. In this file just change these two settings:

```bash
allow_embedding: true
cookie_samesite: none
```

Then you just need to restart the Grafana server by:

```bash
systemctl restart grafana-server
```