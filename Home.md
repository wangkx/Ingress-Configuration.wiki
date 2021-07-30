Welcome to the Ingress-Configuration wiki!

This project is for 2021 Intern Project: https://wiki.hpccsystems.com/display/hpcc/Ingress+Configuration

### Possible activities:
1. Learn Cloud computing 
* Cloud computing concept and major Cloud Computing platforms
  * Quickly go through the website to get basic concepts about Cloud Computing: https://en.wikipedia.org/wiki/Cloud_computing
* Learn Docker, Kubernetes and HELM
  * Quickly go through the website to get basic concepts
    https://www.docker.com/
    https://kubernetes.io/
    https://helm.sh/
2. Learn HPCC on Cloud Computing
* HPCC Functionalities and Components
  * Quickly go through the website to get basic concepts about HPCC Systems: https://d2wulyp08c6njk.cloudfront.net/whitepapers/wp_introduction_HPCC.pdf 
* HPCC components running on major Cloud Computing platforms
  * Quickly go through the website to get basic concepts: https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/Containerized_HPCC_Systems_Platform_EN_US-8.0.10-1.pdf
* ECL Language: learn the language through the following ECL scripts using the ECL Language Reference
  * Script 1: https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/sample.ecl
  * Script 2: https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/httpcall.ecl
  * Script 3: https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/soap_call.ecl
  * ECL Language Reference: https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/ECLLanguageReference_EN_US-8.0.10-1.pdf 
* Ingress and major Ingress Controllers. Which functionalities does Ingress have? 
  * https://kubernetes.io/docs/concepts/services-networking/ingress/
  * https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/
3. Hands on
* Create a GitHub project for Ingress Configuration: https://github.com/
* How to deploy HPCC Systems on major Cloud Computing platforms?
  * https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/Containerized_HPCC_Systems_Platform_EN_US-8.0.10-1.pdf
* Try ECLWatch and run ECL
  * https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/The_ECL_Watch_Manual_EN_US-8.0.10-1.pdf
  * https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/httpcall.ecl
  * https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/soap_call.ecl
* Learn Linux scripts
  * https://github.com/wangkx/Ingress-Configuration/blob/main/scripts/test-playground.sh
4. How to add Ingress controllers to HPCC systems? Student will help to identify any necessary change and add-on in HPCC Platform to support Ingress usage.
* nginx on local Docker Desktop and Azure Kubernetes Service (AKS)
  * https://kubernetes.github.io/ingress-nginx/
  * https://kubernetes.github.io/ingress-nginx/deploy/#docker-desktop
* other Ingress controllers: AWS, GCE, Istio, Ambassador, HAProxy, Kong, etc.
  * https://semaphoreci.com/blog/continuous-blue-green-deployments-with-kubernetes
5. Test HPCC system using Ingress
* Test various Ingress functionalities
  * Traffic splitting based on the hosts and paths (path types)
    * https://kubernetes.github.io/ingress-nginx/user-guide/basic-usage/
    * https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nginx-ingress-with-cert-manager-on-digitalocean-kubernetes
    * https://docs.microsoft.com/en-us/azure/aks/ingress-basic
  * Traffic splitting based on the header, cookie, or service weight
    * https://intl.cloud.tencent.com/document/product/457/38413
  * Blue-green deployment
    * https://semaphoreci.com/blog/continuous-blue-green-deployments-with-kubernetes
  * TLS? TLS termination?
  * Reverse proxy?
  * Ingress Class and default Ingress Class?
  * Update Ingress?
* Test HPCC functionalities
  * Check Activity 
  * Run ECL
  * Check ECL WUs
  * Upload Files
  * Spray Files
  * Check DFU WUs
  * Despray Files
  * Create Queries
  * Check Queries
  * Create Package Maps
  * Check Package Maps
* Identify any limitation of HPCC Systems Cloud with Ingress.
* Log the test processes and results.
6. Write some guidelines for how to use Ingress in HPCC Systems service.
* Installation pre-requests
* How to install and configure?
* How to test?
7. Prepare for the tech talk and the poster
* A table to list all ingress controllers and routing patterns tested for AKS and AWS
* PPTs
* poster

### Weekly schedules:
* Week 1-2: activity #1, #2, #3.
* Week 3-4: activity #4 and #5 for one or two Ingress controllers.
* Week 5: activity #6 for the Ingress controllers in week 3-4.
* Week 6-9: activity #4-6 for other Ingress controllers.
* Week 10-11: makeup tests, finalize guidelines, and activity #7.
* Week 12: backup

### Time line and estimate:
1. Learn Cloud computing (4-6h)
* Cloud computing concept and major Cloud Computing platforms
* Learn Docker, Kubernetes and HELM
2. Learn HPCC on Cloud Computing
* HPCC Functionalities and Components (4-6h)
* HPCC components running on major Cloud Computing platforms (4h)
3. Hands on
* Create a GitHub project for Ingress Configuration: https://github.com/
* How to deploy HPCC Systems on major Cloud Computing platforms?
  * Install Docker Desktop (4-8h)
  * Install HPCC (4h)

2. Learn HPCC on Cloud Computing
* ECL Language (4-6h)
3. Hands on
* Try ECLWatch and run ECL (4-6h)

2. Learn HPCC on Cloud Computing
* Ingress and major Ingress Controllers. Which functionalities does Ingress have? (8-10h)
3. Hands on
* Learn Linux scripts (4-6h)

### Documents:
1. Home page of Amy's project
2. Deployment
* Deploy_HPCC.ipynb: 1st round review (7/28), revised (7/28) and better 
* Helm install.ipynb: 1st round review (7/28), revised (7/28) and better 
* Install HAProxy.ipynb: 1st round review (7/28), revised (7/28) and better
* Install_cert-manager.ipynb: 1st round review (7/28), revised (7/28) and better 
* nginx_deployment.ipynb: 1st round review (7/28), revised (7/28) and better
* New ?
3. Nginx: add - Nginx to the folder name
* Traffic routing.ipynb: revised (7/28) and better, in 2nd review
* Nginx_BasicAuth.ipynb: 1st round review (7/28), revised (7/29) and better
* HTTP-App-Routing.md
* OwnTLScert.ipynb
* TLSstatic.ipynb
* TLS_DynamicIP.ipynb
* TLS-termination.md
* HPCC_TLS.ipynb (rewrite)
4. HAProxy
* Traffic routing.ipynb: revised (7/28) and better
* Nginx_BasicAuth.ipynb: 1st round review (7/28), revised (7/29) and better
* HTTP-App-Routing?
* OwnCert_HAProxy.ipynb
* TLSstatic-HAProxy.ipynb
* Dynamic HAProxy.ipynb
* TLS-termination?
* HAProxy_rewrite.ipynb
