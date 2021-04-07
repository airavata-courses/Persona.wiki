# Goal
* Containerize each microservices, including front-end service
* Establish CI/CD pipeline with Jenkins
* Use Kubernetes cluster to manage and deploy the system to the jetstream
* Scripts for management and deployment on Kubernetes

# Deployment Flow Diagram
* the one we use to represent how our project is automatically deployed from GitHub pushes
![](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/diagrams/deployment_diagram_ver3.png)


# Docker Image Relationships
* We have created a docker image for each of our microservices and tested it locally.
* Later on, we have automated this containerization part using Jenkins, which pulls the code from Github.
* The ideal relationship between containers is as follow
![](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/diagrams/docker_relationship_diagram.png)

## Milestone 3 workflow:
* Each service has its own branch created with {service_name}-Jenkins.
* Any code changes or Git commit in that branch will trigger the pipeline of that particular service.
* It will update the latest image on the Docker hub.
* After the creation of the new image, Jenkins will ssh into the Kubernetes cluster and deploys the latest image using kubernetes deployment file.

Website URL: http://149.165.172.87/
# Details (could be steps to establish each part, or detailed explanation, etc.)


***

<details>
<summary>Establishing CI/CD pipeline using Jenkins</summary>
<h3>Establishing CI/CD pipeline using Jenkins</h3>
For CI/CD part we have used Jenkins that is deployed on a VM on jetstream. We have configured a script to poll from GitHub, which automatically triggers the pipeline when a commit or code change is placed on either of the branches ending with {service-name}-Jenkins.
<br>
<h3> CI/CD Steps: </h3>

- Cloning repository from Github

- Building repository by installing the dependencies using mvn, pip, npm

- running the unit tests of the services

- Building the docker image and pushing it into the docker hub

- Deleting the Local Image

- SSH into kubernetes and applying the deployment files to create a pod/service
<br>

***
Jenkins can be accessed at [Persona_Jenkins](http://149.165.170.161:8080/job/persona/)
 
<br>
UserName: personateam
<br>
Password: personateam
<br>
Below is the snippet of our jenkins pipeline

![Persona_Jenkins](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/diagrams/persona_jenkins.png)
</details>

***

<details>
<summary>VM Creation and kubernetes setup</summary>
<h3>VM Creation and kubernetes setup</h3>
<br>

***
We have followed this [Blog](https://webcache.googleusercontent.com/search?q=cache:0eKg6lu_Kl4J:https://zonca.dev/2021/01/kubernetes-jetstream-kubespray.html+&cd=1&hl=en&ct=clnk&gl=us) for launching instances

<br>

***
Make sure you have access to the jetstream OpenStack account and you can download the openrc.sh file following the steps from here [here](https://iujetstream.atlassian.net/wiki/spaces/JWT/pages/39682064/Setting+up+openrc.sh)

<br>
you can test if you are able to connect OpenStack by using this command: openstack flavor list

<h3>Dependencies</h3>

- Terraform

- Ansible 

<h3> Steps to create VM </h3>
<pre>
* Source {username}-openrc.sh
* git clone https://github.com/zonca/jetstream_kubespray
* git checkout -b branch_v2.15.0 origin/branch_v2.15.0

* openstack floating ip create public
* openstack floating ip list #have a note of the floating ip which is created just now
* CD jetstream_kubespray
</pre>
<br>
open the following cluster.tfvars file
- Terraform

- k8s_master_fips # paste the floating IP created previously 

<pre>
* bash terraform_init.sh
* bash terraform_apply.sh
* The output log of terraform should contain the IP of master node in k8s_master_fips

* export IP=XXX.XXX.XXX.XXX
* ssh ubuntu@$IP
</pre>

To delete the configuration run 
- bash terraform_destroy.sh
<br>
<h3>Installation and Test Ansible</h3>
<pre>
* pip install -r requirements.txt
* eval $(ssh-agent -s)
* ssh-add ~/.ssh/id_rsa
* ansible -i inventory/$CLUSTER/hosts -m ping all #Test the connection through Ansible
</pre>

- inventory/$CLUSTER/group_vars/k8s-cluster/k8s-cluster.yml # include the floating IP of master node

- run with bash k8s_install.sh
<br>
After completion
<pre>
* ssh ubuntu@<ip_of_master_node>
* sudo su
* You can use kubectl commands now

</pre>

</details>

***

