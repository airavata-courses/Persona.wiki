# Goal
* Perform Load testing, Fault Tolerance testing, and Spike Testing to test the performance of our Login Action, Image Service Function, and Landing Pages
* Use Jmeter Testing to find the bottlenecks around performance issues within our applications.
* Use Load testing, Fault Tolerance testing, and Spike Testing to define our system's capabilities and the maximum capacity of user we can withhold. 

## Load testing
We have performed the load test using 10000 threads with 10secs ramp-up time and with loop count 10
<details>
<summary>Login</summary>
<h3>3 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/three_replicas.png)

<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/three_replicas_graph.png)

<br>

<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/five_replocas.png)

<br>

Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/five_replicas-graph.jmx.png)

Login Service requires relatively lower process power, also is less easy to encounter failures. As you can see in the given table, 0% of failure rate is achieved even for 1000 users accessing the login function within 10 sec. Also, notice that 5 replicas have slightly better performance compared to the 3 replicas. We assume it is due to the users are better-distributed amount the duplicated pods, which case each pod's pressure to be lower. 

</details>

***

<details>
<summary>Image Service</summary>
<h4>The following graph will be representing download file functionality of image service</h4>
<h3>3 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/three_replicas_repo.png)

<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/three_replicas_responsetime.png)

<br>

<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/five_replicas_repo.png)

<br>

Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/five_replicas_response.png)

</details>

***

<details>
<summary>Landing Pages</summary>
<h3>We have performed the load test using 10000 threads with 10secs ramp-up time and with loop count 10 </h3>

Below is the snippet of our load test results  with 3 replicas

![Persona_Jenkins](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/Jmeter/Three_replicas_report)

<br>

***
Graph report ![Persona_Jenkins](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/Jmeter/three_replicas_graph.png)

<br>

Below is the snippet of our load test results  with 5 replicas

![Persona_Jenkins](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/Jmeter/five_replicas-graph.png)

<br>

***
Graph report ![Persona_Jenkins](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/Jmeter/five_replicas_graph.png)



</details>

## Fault tolerance
## Spike testing

