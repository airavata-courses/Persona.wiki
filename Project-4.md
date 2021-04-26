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



</details>
//////////////////////////////////////////////////////
<details>
<summary>Image Service</summary>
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
//////////////////////////////////////////////////////////////////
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

