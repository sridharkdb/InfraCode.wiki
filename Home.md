# Mediawiki deployment steps to k8s (AKS) using helm charts and github actions
This wiki helps us to deploy the mediawiki latest build using helm, mysql8 ,docker continers,terraform and github actions,please change the backend azure blob and SP credentials
[Local terraform ](https://github.com/sridharkdb/InfraCode/tree/main/terraform/azure/aks)plan and apply is working. 
CICD entire process is  automated ,please refer [Github Actions](https://github.com/sridharkdb/InfraCode/actions) and  [workflow location](https://github.com/sridharkdb/InfraCode/blob/main/.github/workflows/mk-ci-cd.yaml)
# Pre-requisites
Intall client tools docker,helm,teraform,kubectl,git,azcli,mediawiki latest source code , mysql database ,dockerhub credentials
# Docker Build Steps:
clone this repo and run the docker build using [Dockerfile](https://github.com/sridharkdb/InfraCode/blob/main/dockerbase/mediawiki/Dockerfile) command to create a base image using oraclelinuxi8 cd https://github.com/sridharkdb/InfraCode/tree/main/terraform/azure/aks/charts/mediawiki
`e.g. docker build -t sridharkdb/iac-hyd:mediawiki-oralnx8-v1.0 --no-cache .`
Push the image to Dockerregistry hub 
`docker push  sridharkdb/iac-hyd:mediawiki-oralnx8-v1.0 `

apache access and error logs will be write to stdout and stderr console logs

# Deploy steps:
**1. create a service prinicipal**

`az login --use-device-code` #can also use managed identity OIDC credentials 
`az ad sp create-for-rbac --name <service_principal_name> --role Contributor --scopes /subscriptions/<subscription_id>`

**2. export SP and azure blob storage container credentials **

`export ARM_SUBSCRIPTION_ID="<azure_subscription_id>"`
`export ARM_TENANT_ID="<azure_subscription_tenant_id>"`
`export ARM_CLIENT_ID="<service_principal_appid>"`
`export ARM_CLIENT_SECRET="<service_principal_password>"`

to save the terraform state file we will create a blob storage and note the storage account name , blob container name and folder , we will pass these values at terraform backend provider block.

**3. Configure and Install mysql helm chart**
cd https://github.com/sridharkdb/InfraCode/tree/main/terraform/azure/aks/charts/mysql
 provide the required dbname,dbuser and dbpassword for Mediawiki using mysql helm chart
`helm install mysql --set auth.rootPassword=xxxx,metrics.enabled=true,auth.rootPassword=xxxx, \`
`auth.createDatabase=true,auth.database=mediawiki,auth.username=wiki,auth.password=xxxxx .

**4. Mediawiki DB tables auto population using Helm pre-install hooks**
the Traiditional browser based installation complete process is not good for containers , and copying LocalSettings.php to cotnainer will be challenging I have used  pre-commit helm hook will populate and run the db initilization scripts. copy the LocalSettings.php to configmap.yaml 
make sure to change --server=http://ingress_fqdn to access over public. LocalSettings.php configmap creation is manual step now but will automate 
`php maintenance/install.php --dbname=mediawiki --dbserver="database" --installdbuser=wiki --installdbpass=xxxx \`
`--dbuser=wiki --dbpass=xxxxx --server="http://localhost" --scriptpath=/mediawiki --lang=en --pass=xxxxxx "TechWiki" "admin"`

We should securely call the secret store using oss vault or azure keyvault for demo purpose I have used local secrets and configmaps.

refer the  [configmap.yaml](https://github.com/sridharkdb/InfraCode/blob/main/k8s/charts/mediakwiki/templates/configmap.yaml)

`helm upgrade --install mediawiki ./mediawiki `


 **5. Github Actions setup**
create the github actions for multi stage build and deploy job like for build/push to dockerregistry and terraform to create the AKS cluster (for this demo AKS exposed to public traffic but in general security practice AKS api server should be on private vnet )
And also use the ACR instead the public dockerhub registry .]
Add secrets to repositories in Github

![image](https://github.com/sridharkdb/InfraCode/assets/5213552/11ffc6ba-6160-4bb2-b559-a51a2f7f58a1)


**6 Mediawiki portal access**
using "kubectl porti-forward 8080:80 , go to http://localhost:8080/mediawiki/

**Future improvements:**
1. LocalSettings.php should mask all sensitive info and avoid configmaps or manual secrets passing to k8s 
2. Running helm deploy charts through terraform is not recommended(for just demo purpose used here) , always run deploy charts using cd pipelines 
3. add more logics and templates to Github Actions.
4. SSO integration to Mediawiki login portal.
5. Ingress route or Istio route create and access portal using FQDN 
6. perfomance related all metrics fine tune for production use cases.
7. make the seamless automated build/deploy process to avoid manual steps.
8. use ACR or other private container registry to store docker containers and also AKS should be deployed to private networking we should use self hosted agents in the same network to connect to AKS api server
9. Implement  hooks pre-commit-terraform hooks like terrascan , checkov, tflint , terragrunt 
10. add monitoring and alert metrics and grafana dashboards, and Teams Integration.
11. run backup jobs for database , enable SMTP and other performance improvment steps.
12. update  AKS,Azure terraform resuable code 
13. create the resuable cloud-agnstic terraform code to deploy to variout public cloud vendors
14. test the event driven autoscaling using KEDA for Mediawiki
15. check the Tracing OpenTelemetry tool for  mediawiki web .
