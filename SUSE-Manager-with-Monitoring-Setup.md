# SUSE Manager Monitoring Setup and configuration 

To start, read -- [Official Doc](https://documentation.suse.com/external-tree/en-us/suma/4.0/suse-manager/administration/monitoring.html)

## SUSE Manager Setup
Navigate to: `Admin > Manager Configuration > Monitoring` and click on `Enable Services`

## Prometheus Setup
Parts of this are adapted from several sources and my own trial-and-error efforts.



The monitoring server needs an updated package: 

`wget --no-check-certificate https://psuma.geeko.land/pub/golang-github-prometheus-prometheus-2.11.1-4.1.x86_64.rpm`

OR 

`curl -k https://psuma.geeko.land/pub/golang-github-prometheus-prometheus-2.11.1-4.1.x86_64.rpm -o golang-github-prometheus-prometheus-2.11.1-4.1.x86_64.rpm
`

`zypper in golang-github-prometheus-prometheus`

In this project there is a sample salt state that can push the following files:
* alertmanager.yml
* alert-rules.yml
* prometheus.yml

These files are required in `/etc/prometheus/` 

Edit prometheus.yml to fit your environment

`systemctl enable --now prometheus`

The Prometheus interface should now be avialable at `http://FQDN-montioring-server:9090/targets`
### At this time you will see an error for `http://FQDN:9800/metrics` being `DOWN`, edit the following files.

1. Missing setting in rhn.conf, which is required to have SUSE Manager exposing taskomatic internals in port 9800. 
To fix the Taskomatic export: 

Edit `/etc/rhn/rhn.conf` add the following 

`# Added to enable exposing Taskomatic internals on port 9800, per Joao Cavalheiro`

`prometheus_monitoring_enabled = true`
 
2. Missing JMX metrics. 

`/etc/rhn/taskomatic.conf` add the following (no line breaks): 

`JAVA_OPTS="-Dcom.sun.management.jmxremote.port=3334 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false" `
  
`/etc/sysconfig/tomcat` append the following (no line breaks): 

`-Dcom.sun.management.jmxremote.port=3333 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false `
 
The changes are the same except for the port number.  Taskomatic on port 3334, Tomcat on port 3333 

SUSE Manager/Uyuni Server must be restarted after these changes.
`spacewalk-service restart`

## Grafana Setup
* `zypper in grafana`
* `systemctl enable --now grafana-server`

The Grafana interface should now be available at `http://FQDN-monitoring-server:3000`

The initial login/password is: `admin/admin`

Upon first login you will be prompted to change the password.

### Datasource Setup

At this point a new `Datasource` will need to be configured
`http://FQDN:3000/datasources` - Select `Prometheus`

Under `Settings`:

`Name` set this to `FQDN of the monitoring server`

`HTTP > URL` set this to `http://FQDN:9090`

Everything else can be left to the defaults.

Click `Save & Test` and cross your fingers ... two green boxes will pop up -- `Data source is working` and 
`Datasource updated`

### Dashboard Setup

In this project are two dashboards we will now import.  One for the SUSE Manager server, the other for the client systems.

Now from the left menu select `Dashboards > Manage`

Select `Import`

Select `Upload .json File` and upload the `SUSE_Manager_Server_template.json` available in this project.

Click `Import`

The next page will have several options that need to be filled in:
* Name - (will already be populated from the template json file)
* Unique identifier (uid) - is optional
* Prometheus - Select a Prometheus data source (drop down should have your datasource listed {the monitoring server})
* job_name - (will be empty) Needs to match the SUSE Manager stanza`job_name` from prometheus.yml 

Click `Import`

At this point you should have a working SUSE Manager dashboard.  

To add the client systems dashboard.
Return to left menu select `Dashboards > Manage`

Select `Import`

Select `Upload .json File` and upload the `SUSE_Manager_Client_Systems_template.json` available in this project.

Click `Import`

The next page will have several options that need to be filled in:
* Name - (will already be populated from the template json file)
* Unique identifier (uid) - is optional
* Prometheus - Select a Prometheus data source (drop down should have your datasource listed {the monitoring server})


Click `Import`

At this point you should have a working SUSE Manager Client dashboard.  



