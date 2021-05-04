# Goal

* Deploying our APIs in both IU and TACC instances on jetstream using kubespray documentation. 
* implementing ISTIO on both IU and TACC clouds
* Switching between IU and TACC over any failure using Bluegreen deployment
* Testing the failure scenario

# Deployment Details
<details>
<summary>Blue Green Deployment</summary>
We originally deployed on TACC with 1 kubernete cluster. It will serve as our Blue deployment. The new deployment we will perform on IU server will be green deployment. Detailed steps are here: 
<ul>
<li> Step 1 </li>
<li> Step 2 </li>
<li> Step 3 </li>
<li> ...... </li>
</ul>
The green deployment IP address is 8.8.8.8. It will contain basically the same functionality with blue deployment. Blue and Green Deployment will be switching alternately when a large update is made, which will minimize the down time of our web-application
</details>

<br />

<details>
<summary>Blue Green Pipeline with Jenkins</summary>
Have a environment variable that represents whether the current code is deployed in Blue or Green server. 
If there is a major update, change the environment variable to the opposite (if it indicate blue, change it to green, vise versa)
<br />
<ul>
<li> Cloning repository from Github </li>
<li> Building repository by installing the dependencies using mvn, pip, npm </li>
<li> running the unit tests of the services </li>
<li> Building the docker image and pushing it into the docker hub </li>
<li> Deleting the Local Image </li>
<li> Target the corresponding server (IU or TACC), according to the environment variable </li>
<li> SSH into kubernetes and applying the deployment files to create a pod/service </li>
</ul>
</details>

<br />

<details>
<summary>ISTIO setup on service</summary>
ISTIO will be setted up for better communication between each microservices, the setup will be complete for both blue and green deployment. Here are the steps for setting it up
<br />
<ul>
<li> SSH into the kubernete cmd of blue/green deployment  </li>
<li> download ISTIO with "<i>curl -L https://istio.io/downloadIstio | sh -</i>" </li>
<li> config ISTIO profile file and store it into "<i>./istio/persona_profile</i>"</li>
<li> install ISTIO with "<i>istioctl install --set profile=persona_profile -y"  </li>
<li> applying the deployment files to create a pod/service </li>
<li> run testing and further steps... </li>
</ul>
</details>


# Testing & Result
* We will perform a similar load test for the green deployment, for the test result of our blue deployment please see the page `Project 4`
* Fault tolerance will be performed again to test if one of the blue/green server dies, the program can still function. 
* Test graph and result will be posted later


# What we have learned
* Blue Green Deployment can greatly decrease the downtime caused by large updates
* Microservice communication can be further strengthened with ISTIO
* ......