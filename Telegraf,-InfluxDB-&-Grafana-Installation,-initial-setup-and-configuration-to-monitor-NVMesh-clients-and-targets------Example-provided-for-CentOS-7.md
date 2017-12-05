InfluxDB is the time series database storing the data its receiving from the Telegraf agents.<br>
Grafana is the visualization tool being used to visualize the data stored in the InfluxDB time series database.<br> 

# 1. Preparation
Download the Telegraf and InfluxDB rpm packages here: [Influxdata Download Page](https://portal.influxdata.com/downloads)
 <br>
You need to install the Telegraf package on every target and client you intend to monitor.<br>
Download the Grafana rpm packages here: [Grafana Download Page](https://grafana.com/grafana/download)<br>
The InfluxDB and Grafana package and services only needs to be installed on one host/server which will host the InfluxDB instance and/or the Grafana service/instance. You can install all together on the same host/server or separate hosts/servers.<br>
The NVMesh Telegraf Plugin is only needed on the NVMesh Client machines where the NVMesh Volumes will be attached to and in use. <br>
# 2. Installation
Change into the download folder containing the rpm packages.<br>
Install the Telegraf package: _sudo yum localinstall telegraf-x.x.x.x86_64.rpm_ <br>

Install the InfluxDB package: _sudo yum localinstall influxdb-x.x.x.x86_64.rpm_ <br>

Install the Grafana package: _sudo yum localinstall grafana-x.x.x-x.x86_64.rpm_ <br>

Copy the _nvmesh_telegraf.py_ file to _/opt/NVMesh/_<br>
Make sure its executable _chmod+x /opt/NVMesh/nvmesh_telegraf.py_

# 3. Verify the services and service configuration
Check if the InfluxDB service is running: _sudo systemctl status influxdb_<br>

If the service is NOT running, run/issue the following commands:<br>
_sudo systemctl daemon-reload_<br>
_sudo systemctl enable influxdb_<br>
_sudo systemctl start influxdb_<br>

Verify if the InfluxDB service is running now: _sudo systemctl status influxdb_


Check if the Telegraf service is running:_sudo systemctl status telegraf_

If the service is NOT running, run/issue the following commands:<br>
_sudo systemctl enable telegraf_
_sudo systemctl start telegraf_

Verify if the Telegraf service is running now: _sudo systemctl status telegraf_

The default installation should create a configuration file with System Stats as an input plugin and InfluxDB as an output plugin.

Double check the configuration file at /etc/telegraf/telegraf.conf for the relevant input and output settings. 
It should be configured with the following settings:

    [agent]
    interval = "1s"
    precision = ""
    
    [[outputs.influxdb]]
    urls = ["http://<the IP of your InfluxDB server>:8086"]
    database = "telegraf"
    retention_policy = ""
    write_consistency = "any"
    timeout = "5s"

    [[inputs.cpu]]
    percpu = true
    totalcpu = true
    collect_cpu_time = false

    [[inputs.diskio]]
 
    [[inputs.kernel]]
 
    [[inputs.mem]]

    [[inputs.processes]]

    [[inputs.system]]

    [[inputs.exec]]
    commands = ["/opt/NVMesh/nvmesh_telegraf.py"]
    timeout = "5s"
    data_format = "influx"

Restart the Telegraf service: _systemctl restart telegraf_

Check if the Grafana service is running: _sudo systemctl status grafana-server_

If the service is NOT running, run/issue the following commands:<br>
_sudo systemctl enable grafana-server_<br>
_sudo systemctl start grafana-server_<br>

# Initial Grafana setup and dashboard configuration
Assuming everything is up and running you should be able to connect to and configure Grafana to show NVMesh client and target data.<br> 
Point your web browser to: _http://the_Grafana_server_IP_address:3000_

Login with user: admin and password: admin<br>
The next step is to point and connect Grafana to the InfluxDB data base instance. Configure the data source as shown in the picture below:<br>
![](https://github.com/Excelero/telegraf-plugin/blob/master/grafana-dashboards/Screen%20Shot%202017-12-05%20at%201.50.22%20PM.png)

Click <Save & Test>

Next is to install and configure the preconfigured Dashboards and Views.<br>
From the top left corner, navigate to Dashboards > Import and click on <Upload .json File> and select the Dashboard JSON file which can be found here: [Preconfigured NVMesh Grafana Dashboards](https://github.com/Excelero/telegraf-plugin/tree/master/grafana-dashboards)<br>

![](https://github.com/Excelero/telegraf-plugin/blob/master/grafana-dashboards/Screen%20Shot%202017-12-05%20at%201.58.37%20PM.png)

Select InfluxDB as the data source and click on <Import>.<br>

Repeat the previous step with all the Dashboard JSON files.


Further information can be found here:<br>
Grafana - http://docs.grafana.org/<br>
InfluxDB - https://docs.influxdata.com/influxdb/v1.3/introduction/getting_started/<br>