# Security Measures: Historical Data Platform & UI

<em>Last updated Oct 20, 2021</em>
##### Table of Contents  
[Environment](#Environment)<br>
[Data Types](#Data-Types)<br>
[Data Insertion](#Data-Insertion)<br>
[Data Retention](#Data-Retention)<br>
[Data Encryption](#Data-Encryption)<br>
[Sensitive Data Masking](#Sensitive-Data-Masking)<br>
[Blocklist](#Blocklist)<br>
[HDP and Puppet Server](#HDP-and-Puppet-Server)<br>
[Scanning the HDP Containers](#Scanning-the-HDP-Containers)<br>
[RBAC](#RBAC)<br>
[Access Logs](#Access-Logs)<br>
[Services and Ports](#Services-and-Ports)<br>
[Custom Certificates](#Custom-Certificates)<br>
<a name="headers"/>

This document covers the configurations and security measures available for the historical data platform (HDP) and the UI installation on-prem. Both are referred to in this document as “the platform”. 

### Environment
The current version of the HDP and UI will be installed on-prem and these measures refer to this installation environment.

### Data Types
The data types stored in the historical data platform include Puppet facts, custom facts, trusted facts, configuration data from the RAL, and PE run reports. Catalogs are not included. 
 
### Data Insertion
The HDP uses Puppet’s [public key infrastructure (PKI)](https://puppet.com/docs/puppet/7/ssl_certificates.html) to ensure that the source of PE data is legitimate and to prevent other sources from inserting data into the historical database.

### Data Storage
On-prem installations use Minio buckets for object storage and ElasticSearch indices for document storage. Redis is also used for internal HDP requests (not user data) and this information is kept for up to one day. Requests between the HDP, ElasticSearch, and Minio occur on a private docker network and there is no cross-host communication. Cross-host communication only occurs when uploading and querying data in the UI. 

It is also possible to provision your own storage services, contact the Puppet team if you would like to pursue this option. 

### Data Retention
There are currently no limits on the amount of time that data can be stored in the HDP. 

### Data Encryption
For on-prem installations the HDP applies encryption to in-flight data using TLS (Transport Layer Security). There is no application-level encryption for data-at-rest, but this may be added at the infrastructure level by your operations teams.

### Sensitive Data Masking
Puppet uses the sensitive data type to mark your sensitive data. This ensures that sensitive data is not displayed in the console, reports, or other Puppet applications, see the documentation [here](https://puppet.com/docs/puppet/7/lang_data_sensitive.html) for more information. The HDP ingests data from Puppet Enterprise after the sensitive data type has already been applied, so it respects this data type and will not display any items marked as sensitive. Currently, the HDP does not perform any masking of data that is not marked with the sensitive data type. This data could include passwords, firewall rules, OS Version, IP Addresses, or any other data considered proprietary or controlled by your organization.  

Contact the Puppet Team if you have any specific requirements.

### Blocklist
It is possible to exclude facts from insertion into the HDP using a blocklist configuration. Contact the Puppet team if you are interested in pursuing this option.

### HDP and Puppet Server
The HDP is configured so that it is not possible to send and modify data in the Puppet Server. For installations using SSO, Okta issues OIDC tokens and the only acceptable “audience” is the HDP. This ensures that the tokens provided to the HDP are only valid in the HDP environment, so it is not possible to use these tokens in another Puppet context for any action.

### Scanning the HDP Containers 
The HDP containers can be pushed into an artifactory and scanned for vulnerabilities before use in your environment. Here are the details:

Project Blackfish / HDP is deployed using docker. For internal use and testing, it is deployed via kubernetes. The puppet module, puppetlabs-hdp, is deployed using docker compose, and the PAM installation version is also deployed via kubernetes.

There are 6 containers deployed via the HDP Module via docker-compose:

1. HDP Core
2. Blackfish UI
3. Minio (s3 server)
4. Elasticsearch
5. Redis
6. UI Frontend (nginx)

The Blackfish UI and HDP Core both undergo Artifactory XRay Scanning during the CD build process, before being pushed to a Puppet GCR instance. Each image build is attached to a specific code commit, and the current method to specify an HDP "version" is via big mix of all the different container tags.

For example, you might have a resource declaration like:

```
   class { 'hdp::app_stack':
    dns_name                     => 'hdp-example',
    image_repository             => 'gcr.io/hdp-gcp-316600',
    image_prefix                 => 'puppet/hdp-' ## The default value
    hdp_version                  => 'c9ad3d2',
    ui_version                   => '91d5e05',
    frontend_version             => '7bac28b',
  }
```

Here, we specify that we want the UI, HDP Core, and Frontend (the tls terminator / UI load balancer) containers tagged with these hashes, pulled from Puppet's HDP GCR. If you wish to pin your containers to something more human friendly, while also downloading the images for safe-keeping incase something happens to Puppet's infrastructure, you can retag and all your images locally:

```
docker pull gcr.io/hdp-gcp-316600/puppet/hdp-data-ingestion:c9ad3d2
docker tag gcr.io/hdp-gcp-316600/puppet/hdp-data-ingestion:c9ad3d2 $MY_REGISTRY/puppet/hdp-data-ingestion:latest
docker push $MY_REGISTRY/hdp-data-ingestion:latest

docker pull gcr.io/hdp-gcp-316600/puppet/hdp-ui:91d5e05
docker tag gcr.io/hdp-gcp-316600/puppet/hdp-ui:91d5e05 $MY_REGISTRY/puppet/hdp-ui:latest
docker push $MY_REGISTRY/hdp-ui:latest

docker pull gcr.io/hdp-gcp-316600/puppet/hdp-ui-frontend:7bac28b
docker tag gcr.io/hdp-gcp-316600/puppet/hdp-ui-frontend:7bac28b $MY_REGISTRY/puppet/hdp-ui-frontend:latest
docker push $MY_REGISTRY/hdp-ui-frontend:latest

docker pull docker.elastic.co/elasticsearch/elasticsearch-oss:7.10.1
docker tag docker.elastic.co/elasticsearch/elasticsearch-oss:7.10.1 $MY_REGISTRY/hdp-elasticsearch:latest
docker push $MY_REGISTRY/hdp-elasticsearch:latest

docker pull redis:6.2.4-buster
docker tag redis:6.2.4-buster $MY_REGISTRY/hdp-redis:latest
docker push $MY_REGISTRY/hdp-redis:latest

docker pull minio/minio:RELEASE.2021-04-22T15-44-28Z
docker tag minio/minio:RELEASE.2021-04-22T15-44-28Z $MY_REGISTRY/hdp-minio:latest
docker push $MY_REGISTRY/hdp-minio:latest
```

Once all the images are pushed to your artifactory, you can use XRay to scan them yourself for vulnerabilities, and any other scanning tool you'd like to use. Your HDP app_stack class would then become:

```
   class { 'hdp::app_stack':
    dns_name                     => 'hdp-example',
    image_repository             => "$MY_REGISTRY",
    image_prefix                 => 'puppet/hdp-' ## Still default!
    hdp_version                  => 'latest',
    ui_version                   => 'latest',
    frontend_version             => 'latest',

    elasticsearch_image => "$MY_REGISTRY/hdp-elasticsearch:latest"
    minio_image         => "$MY_REGISTRY/hdp-minio:latest"
    redis_image         => "$MY_REGISTRY/hdp-redis:latest"
  }
```

Then, your image versions are pinned to whatever you downloaded in the previous step, you are able to re-deploy even in the case of a Puppet infra outage, and you are also able to run your own scans via whatever container registry tool you like.

### RBAC
There are two methods of logging into the platform:
#### SSO with Okta
The HDP supports Okta OIDC protocol to authenticate user accounts. All users who access your organization’s platform using Okta credentials will have the same level of authorization and permissions. We recommend enabling SSO to access your HDP environment.

#### Basic Authentication 
Basic authentication uses a single username and password. All users logging into your organization’s platform using these credentials will have the same level of authorization and permissions. For security best practices we support pre-hashed passwords using the posix crypt (c) format. 

### Access Logs
User access and actions are tracked in the logs, these are set to “admin” by default. It is possible to modify the types of logs that are tracked by changing this to all or none. 
1. “All” will track all queries and administrative actions
1. “Admin” will only track administrative actions
1. “None” will not track any queries or administrative actions
```
HDP_ADMIN_ACCESS_LOG_LEVEL=[<"none", "admin", or "all">]
access_log_level => "none",
```

### Services and Ports
By default the Primary server and any compilers will contact the HDP host on port 9091. 
The user interface will be served on ports 80, 443, and 9092. These can be modified as needed.
```
 Integer $hdp_port = 9091,
 Integer $hdp_ui_http_port = 80,
 Integer $hdp_ui_https_port = 443,
 Integer $hdp_query_port = 9092,
 ```

### Custom Certificates
It is possible to use custom certificates, see the steps that Puppet has defined [here](https://puppet.com/docs/pe/2021.3/use_a_custom_ssl_cert_for_the_console.html) or these custom configurations for the HDP module: 

#### Enable TLS using puppet-managed certs on the frontend:
```
class { 'hdp::app_stack':
  dns_name     => '<http://hdp-app.example.com>',
  ui_use_tls   => true,
  ui_key_file  => $profile::ssl::hdp_keyfile,
  ui_cert_file => $profile::ssl::hdp_full_chain,
}
```

#### Enable TLS using manually managed certs on the frontend:
```
class { 'hdp::app_stack':
  dns_name                     => '<http://hdp-app.example.com>',
  ui_use_tls                   => true,
  ui_cert_files_puppet_managed => false,
  ui_key_file                  => '/etc/pki/private/hdp-app.key',
  ui_cert_file                 => '/etc/pki/certs/full-chain.crt',
}
```

