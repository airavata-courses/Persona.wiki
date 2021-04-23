# Goal
Jmeter helps to find the bottlenecks around performance issues within our applications. through load, fault, and spike test we can define our system capabilities and the maximum capacity of users our system can withheld. 
***
# Load testing
For the load testing, we have tested the Login, image service and landing page

<details>
<summary>We have performed the load test using 10000 threads with 10secs ramp-up time and with loop count 10 </summary>
<h3>Login</h3>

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

* Fault tolerance
* Spike testing

