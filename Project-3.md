# Goal
* Containerize each microservices, including front-end service
* Establish CI/CD pipeline with Jenkins
* Use Kubernetes cluster to manage and deploy the system to the jetstream
* Scripts for management and deployment on Kubernetes

# Diagrams:
## Deployment Flow Diagram
* the one we use to represent how our project is automatically deployed from GitHub pushes
## Docker
* We have created a docker image for each of our microservices and tested it locally.
* Later on, we have automated this containerization part using Jenkins, which pulls the code from Github.

## Milestone 3 workflow:
* Each service has its own branch created with {service_name}-Jenkins.
* Any code changes or Git commit in that branch will trigger the pipeline of that particular service.
* It will update the latest image on the Docker hub.
* After the creation of the new image, Jenkins will ssh into the Kubernetes cluster and deploys the latest image using kubernetes deployment file.

Website URL: http://149.165.172.87/
# Details (could be steps to establish each part, or detailed explanation, etc.)

<details>
<summary>Dockerizing each service</summary>
<h3>Dockerizing each service</h3>
Docker info in here
</details>

<details>
<summary>Establishing CI/CD pipeline using Jenkins</summary>
<h3>Establishing CI/CD pipeline using Jenkins</h3>
CI/CD info in here
</details>

<details>
<summary>VM Creation and kubernetes setup</summary>
<h3>VM Creation and kubernetes setup</h3>
Kubernetes steps here
</details>

<details>
<summary>Deployed to Jetstream</summary>
<h3>Deployed to Jetstream</h3>
Deploying containerized services from dockerhub to kubernetes cluster using CI/CD jenkins pipeline
</details>




