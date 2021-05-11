Welcome to the Ingress-Configuration wiki!
### Possible activities:
1.	Learn basics of HPCC. 
* Functionalities and Components
* https://d2wulyp08c6njk.cloudfront.net/whitepapers/wp_introduction_HPCC.pdf 
* (quickly go through to get basic concepts)
* o	ECL Language: ECL Basic, HTTPCALL, and SOAPCALL
* https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/ECLLanguageReference_EN_US-8.0.10-1.pdf 
* Quickly go through page 1-89 to get the idea about ECL.
2.	Learn HPCC on Cloud Computing
o	Cloud computing concept and major Cloud Computing platforms
o	HPCC components running on major Cloud Computing platforms
https://hpccsystems.com/blog/path-to-cloud
(quickly go through to get basic concepts)
o	What is Ingress and which major Ingress Controllers
https://kubernetes.io/docs/concepts/services-networking/ingress/
https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/
o	Which functionalities does Ingress have? 
3.	Hands on
o	Create a GitHub project for Ingress Configuration
o	How to deploy HPCC Systems on major Cloud Computing platforms
https://d2wulyp08c6njk.cloudfront.net/releases/CE-Candidate-7.4.8/docs/EN_US/Installing_and_RunningTheHPCCPlatform_EN_US-7.4.8-1.pdf
o	Try ECLWatch and learn more ECL
https://cdn.hpccsystems.com/releases/CE-Candidate-8.0.10/docs/EN_US/The_ECL_Watch_Manual_EN_US-8.0.10-1.pdf
https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/httpcall.ecl
https://github.com/wangkx/Ingress-Configuration/blob/main/ecl/soap_call.ecl
o	Learn Linux scripts
https://github.com/wangkx/Ingress-Configuration/blob/main/scripts/test-playground.sh

4.	How to add Ingress controllers to HPCC systems? Student will help to identify any necessary change and add-on in HPCC Platform to support Ingress usage.
o	nginx on local Docker Desktop and Azure Kubernetes Service (AKS)
https://kubernetes.github.io/ingress-nginx/
https://kubernetes.github.io/ingress-nginx/deploy/#docker-desktop
o	AWS, GCE, Istio, Ambassador, HAProxy, Kong, etc.
https://semaphoreci.com/blog/continuous-blue-green-deployments-with-kubernetes

5.	Test HPCC system using Ingress
o	Test various Ingress functionalities
	Traffic splitting based on the hosts and paths (path types)
https://kubernetes.github.io/ingress-nginx/user-guide/basic-usage/
https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nginx-ingress-with-cert-manager-on-digitalocean-kubernetes
	Traffic splitting based on the header, cookie, or service weight
https://intl.cloud.tencent.com/document/product/457/38413
	Blue-green deployment
https://semaphoreci.com/blog/continuous-blue-green-deployments-with-kubernetes
	TLS?
	Ingress Class and default Ingress Class?
	Update Ingress?

o	Test HPCC functionalities
	Check Activity 
	Run ECL
	Check ECL WUs
	Upload Files
	Spray Files
	Check DFU WUs
	Despray Files
	Create Queries
	Check Queries
	Create Package Maps
	Check Package Maps

o	Identify any limitation of HPCC Systems Cloud with Ingress.
o	Log the test processes and results
6.	Write some guidelines for how to use Ingress in HPCC Systems service.
o	Installation pre-requests
o	How to install and configure
o	How to test
7.	Prepare for the tech talk and the poster
o	A table to list all ingress controllers and routing patterns tested for AKS and AWS
o	PPTs
o	poster

Weekly schedules:

•	Week 1: activity #1, #2, #3.
•	Week 2-3: activity #4 and #5 for one or two Ingress controllers.
•	Week 4: activity #6 for the Ingress controllers in week 2.
•	Week 5-8: activity #4-6 for other Ingress controllers.
•	Week 9-10: makeup tests, finalize guidelines, and activity #7.
•	Week 11: backup

