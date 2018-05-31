# TOC
* [Concept and Overview](#concept-and-overview)  
* [Install Cloud GCE plugin in ES](#install-cloud-gce-plugin-in-es)  
* [Configure Permissions and Network of the instance](#configure-permissions-and-network-of-the-instance)

## Concept and Overview
### Hermes with ES Unicast
* Enable **scaling out/in with Unicast** (reserving IP(s) are required)
 * Unicast - **pre-defined** list of ES hosts

![](https://drive.google.com/uc?id=0B78KhWqVkVmtSUROY0l4VldiS3c)

### DHermes under Instance group
![](https://drive.google.com/uc?id=0B78KhWqVkVmtLU91My1tM2ZYcTQ)

### *Dynamically* ES Scaling Out/In in GCE
* [GCE Cloud Plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/current/cloud-gce.html)
* [Cloud API](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce-usage-discovery-tips.html#cloud-gce-usage-discovery-tips-permissions)

![](https://drive.google.com/uc?id=0B78KhWqVkVmtcWJtMklNOUw3djQ)

### Live Bunch Upgrade
* [index.number_of_replicas](https://www.elastic.co/guide/en/elasticsearch/guide/current/_index_settings.html): 1
 * scaling **out** a bunch of Upgrade Instances
 * scaling **in One** legacy instance at a time (due to replica factor is One)

![](https://drive.google.com/uc?id=0B78KhWqVkVmtNG10RlpVNnk4b1k)

## [Install Cloud GCE plugin in ES](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce.html)
### Installation
`bin/plugin install cloud-gce`

### Configure discovery
`conf\elasticsearch.yml`
```
network.host: _gce_

cloud:
  gce:
      project_id: <your-google-project-id>
      zone: <your-zone>
discovery:
      type: gce
      gce:
          tags: hermes        # filter by GCE tags
```

### Altering log level for detail information (optional)
`conf/logging.yml`
```
discovery.gce: TRACE
```

## Configure Permissions and Network of the instance
### [Setting up GCE default service account with **correct access scopes**](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce-usage-discovery-tips.html#cloud-gce-usage-discovery-tips-permissions)
* Ensure flag `compute-rw` is set under API access [scopes](https://cloud.google.com/sdk/gcloud/reference/compute/instances/create#--scopes) setting during the [instance creation](https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances#using).

  <img src="https://drive.google.com/uc?id=0B78KhWqVkVmtMGdnakpwdlFJTzA" width=100 />

### Assign instance with Tag for ES discovery
* GCE cloud plugin is able to [filter instance by tags](https://www.elastic.co/guide/en/elasticsearch/plugins/current/cloud-gce-usage-discovery-tags.html#cloud-gce-usage-discovery-tags).

  <img src="https://drive.google.com/uc?id=0B78KhWqVkVmtclItZHJWaTE0Rk0" />

* check the firewall rule (tag) on the **identical** network (VPC)
  * firewall rule in default Network
![](https://drive.google.com/uc?id=1s40_Mkl_3YmarUDNigkiIXXPNAXBG83E)

  * the Network which the instance apply to  
![](https://drive.google.com/uc?id=1PecB79VgYF28a47rx1UaFUL_vtUFUTER)

## Refenece
* [GCE cloud plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/2.3/cloud-gce.html)
* [GCE Discovery](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-discovery-gce.html)
* [GCE - Setting up an instance with access scopes](https://cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances#using)
