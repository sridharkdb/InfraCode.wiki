# Mediawiki deployment steps to k8s (AKS) using helm charts and github actions
# pre-requisites 
docker,helm,teraform,kubectl,git,mediawiki latest source code , mysql database , dockerhub
# Docker Build Steps:
clone this repo and run the docker build using [Dockerfile](https://github.com/sridharkdb/InfraCode/blob/main/dockerbase/mediawiki/Dockerfile) command to create a base image using oraclelinuxi8
`e.g. docker build -t sridharkdb/hyd-devops:v1.41.0-mediawiki-oralnx8.9 --no-cache .`
Push the image to Dockerregistry hub 
`docker push  sridharkdb/hyd-devops:v1.41.0-mediawiki-oralnx8.9 --no-cache .`

# AKS steps:
**1. create a service prinicipal**

`az login --use-device-code`
`az ad sp create-for-rbac --name <service_principal_name> --role Contributor --scopes /subscriptions/<subscription_id>`

**2. export SP credentials**

`export ARM_SUBSCRIPTION_ID="<azure_subscription_id>"`
`export ARM_TENANT_ID="<azure_subscription_tenant_id>"`
`export ARM_CLIENT_ID="<service_principal_appid>"`
`export ARM_CLIENT_SECRET="<service_principal_password>"`

**3. Github Actions setup**
create the github actions for multi stage build and deploy job like for build/push to dockerregistry and terraform to create the AKS cluster (for this demo AKS exposed to public traffic but in general security practice AKS api server should be on private vnet )
And also use the ACR instead the public dockerhub registry .


**4. Mediawiki helm chart preparation:
We have multiple options to automate the Mediawiki DB tables auto creation and LocalSettings.php using 
go to mediawiki container to sourcecode location /var/www/mediawiki and make sure to change --server=http://ingress_fqdn to access over public .
`php maintenance/install.php --dbname=mediawiki --dbserver="database" --installdbuser=wiki --installdbpass=xxxx \`
`--dbuser=wiki --dbpass=xxxxx --server="http://localhost" --scriptpath=/mediawiki --lang=en --pass=xxxxxx "TechWiki" "admin"`


 

