# SUSE Manager Monitoring Setup and configuration 
## Prometheus Setup
Parts of this are adapted from several sources and my own trial-and-error efforts.

To start, read -- [Official Doc](https://documentation.suse.com/external-tree/en-us/suma/4.0/suse-manager/administration/monitoring.html)

The monitoring server needs an updated package: 

wget --no-check-certificate https://psuma.geeko.land/pub/golang-github-prometheus-prometheus-2.11.1-4.1.x86_64.rpm 

`zypper in golang-github-prometheus-prometheus`
`systemctl enable --now prometheus`

The Prometheus interface should now be avialable at `http://FQDN-montioring-server:9090`

In this project there is a sample salt state that can push the following files:
* alertmanager.yml
* alert-rules.yml
* prometheus.yml
These files are required in `/etc/prometheus/` 
Edit prometheus.yml to fit your environment

## Grafana Setup
`zypper in grafana`
`systemctl enable --now grafana-server`

The Grafana interface should now be available at `http://FQDN-monitoring-server:3000`


