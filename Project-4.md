# Goal
* Perform Load testing, Fault Tolerance testing, and Spike Testing to test the performance of our Login Action, Image Service Function, and Landing Pages
* Use Jmeter Testing to find the bottlenecks around performance issues within our applications.
* Use Load testing, Fault Tolerance testing, and Spike Testing to define our system's capabilities and the maximum capacity of user we can withhold. 

## Testing Detail
We have performed the load test using 10000 threads with 10secs ramp-up time and this continues till loop count 10



<details>
<summary><strong>Login</strong></summary>
<br />
<ul>
<li>
<details>

<summary>Load Testing</summary>


<ul>


<li>
<h3>3 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/three_replicas.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/three_replicas_graph.png)
<br>
</li>


<li>
<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/five_replocas.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/five_replicas-graph.jmx.png)
</li>


<li>
Login Service requires relatively lower process power, also is less easy to encounter failures. As you can see in the given table, 0% of failure rate is achieved even for 1000 users accessing the login function within 10 sec. Also, notice that 5 replicas have slightly better performance compared to the 3 replicas. We assume it is due to the users are better-distributed amount the duplicated pods, which case each pod's pressure to be lower. 
</li>


</ul>

</details>
</li>





<li>
<details>
<summary>Fault Tolerance</summary>
<ul>
<li>
Report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/fault-tolerance-repo.png)
</li>


<li>
Graph:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/fault-tolerance-graph.png)
</li>


<li>
As you can see, even after killing some pods, the user service still runs very well with 10000 thread test, which implies the stability of the user service and the very less resource that it requires
</li>

</ul>
</details>
</li>





<li>
<details>
<summary>Spike Testing</summary>
<ul>

<li>
<h3>3 replicas</h3>
spike test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/threeReplicasSummaryReport.png)
<br />

<details>
<summary>Graph report</summary>

<ul>
<li>
Transaction per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/threeReplicasTransactionsperSecond.png)
</li>
<li>
Response Times Over Time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/threeReplicasResponseTimesOverTime.png)
</li>
<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/threeReplicasBytesThroughputOverTime.png)
</li>
</ul>
</details>
<br>
</li>



<li>

<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/fiveReplicas_summaryreport.png)
<br />


<details>
<summary>Graph report</summary>

<ul>

<li>
Ultimate Thread Group Setup

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/UltimateThreadGroupSetup.png)
</li>

<li>
Transaction Per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/fiveReplicasTransactionsperSecond.png)
</li>

<li>
Active Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/threeReplicasActiveThreadsOverTime.png)
</li>

<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/FiveReplocasBytesThroughputOverTime.png)
</li>
</ul>
</details>
</li>

</ul>
</details>
</li>
</ul>




</details>

***


<details>
<summary><strong>Image Service</strong></summary>
<br />
<ul>
<li>
<details>
<summary>Load Testing</summary>

<ul>


<li>
<h3>3 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaSummaryReport.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/three_replicas_responsetime.png)
<br>

<details>
<summary>Detailed Graph Results</summary>
<ul>
<li>
Hit Per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaHitsperSecond.png)
</li>
<li>
Transactions per second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaTransactionsperSecond.png)
</li>
<li>
Response Times Over Time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaResponseTimesOverTime.png)
</li>
<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaBytesThroughputOverTime.png)
</li>
<li>
Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/ThreeReplicaActiveThreadsOverTime.png)
</li>
</ul>
</details>
</li>



<li>
<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FiveReplicasSummaryReport.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveService/five_replicas_response.png)

<br>
<details>
<summary>Detailed Graph Results</summary>
<ul>
<li>
Hit Per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FiveReplicasHitspersecond.png)
</li>
<li>
Transactions per second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FiveReplicasTransactionsperSecond.png)
</li>
<li>
Response Times Over Time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FiveReplicasResponseTimesOverTime.png)
</li>
<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FiveReplicasBytesThroughputOverTime.png)
</li>
<li>
Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/Five_replicasActiveThreadsOverTime.png)
</li>
</ul>
</details>
</li>



<li>
This Load test has been conducted aligning with the same thread config of the login service, From the results we can observe from the stats that with increase of 5 replicas, it can able to handle more throughput than the load test conducted with 3 replicas. Also, The graph might not show up very clearly, but the 5 replicas take 50% less response time compare to the 3 replicas. Because image service needs to handle larger file data, As we are retrieving the images through base64 format, thats causing the more response time than the login load testing. 
</li>


</ul>

</details>
</li>


<li>
<details>
<summary>Fault Tolerance</summary>
<ul>
<li>
Report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FaultToleranceSummaryReport.png)
</li>

<li>
Graph:

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveService/fault_tolerance_responsetime.png)

<details>
<summary>Detailed Graph Results</summary>
<ul>
<li>
Hit Per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/faultToleranceHitsperSecond.png)
</li>
<li>
Transactions per second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/Faulttolerance_TransactionsperSecond.png)
</li>
<li>
Response Times Over Time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/faultToleranceResponseOverTime.png)
</li>
<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/FaultToleranceBytesThroughputOverTime.png)
</li>
<li>
Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/faultToleranceActiveThreadsOverTime.png)
</li>
</ul>
</details>

</li>

</ul>
</details>
</li>

<li>

<details>
<summary>Spike Testing</summary>
<ul>
<li>
Report:

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/three_replicasSummaryReport.png?raw=true)
</li>

<li>
Graph:
<details>
<summary>Three Replicas Detailed Graph Results</summary>
<ul>
<li>
Transactions per second

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/threereplicasTransactionsperSecond.png?raw=true)
</li>
<li>
Response Times Over Time

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/threeReplicasResponseTimesOverTime.png?raw=true)
</li>
<li>
Throughput over time

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/ThreeReplicasBytesThroughputOverTime.png?raw=true)
</li>
<li>
Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/spikeTestingActive%20ThreadsOverTime.png)
</li>
</ul>
</details>



<details>
<summary>Five Replicas Detailed Graph Results</summary>
<ul>
<li>
Transactions per second

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/threereplicasTransactionsperSecond.png?raw=true)
</li>
<li>
Response Times Over Time

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/threeReplicasResponseTimesOverTime.png?raw=true)
</li>
<li>
Throughput over time

![](https://github.com/airavata-courses/Persona/blob/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/ThreeReplicasBytesThroughputOverTime.png?raw=true)
</li>
<li>
Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/DriveServiceNew/SpikeTesting/spikeTestingActive%20ThreadsOverTime.png)
</li>
</ul>
</details>
</li>

</ul>
</details>
</li>


</details>

***

<details>
<summary><strong>Landing Page</strong></summary>
<br />
<ul>
<li>
<details>
<summary>Load Testing</summary>

<ul>


<li>
<h3>3 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/three_replicas_report.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/three_replicas_response.png)
<br>
</li>



<li>
<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/five_replicas_summary.png)
<br>
Graph report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/five_replicas_graph.png)
</li>



<li>
Report goes here!!
</li>


</ul>

</details>
</li>


<li>
<details>
<summary>Fault Tolerance</summary>
<ul>
<li>
Report:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/fault_tolerance.png)
</li>

<li>
Graph:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/fault_tolerance_graph.png)
</li>

</ul>
</details>
</li>
</ul>

<li>
<details>
<summary>Spike Testing</summary>
<ul>

<li>
<h3>3 replicas</h3>
spike test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/threeReplicas_SummaryReport.png)
<br />

<details>
<summary>Graph report</summary>

<ul>
<li>
Transaction per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/threereplicasTransactionsperSecond.png)
</li>
<li>
Response Times Over Time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/threeReplicasResponseTimesOverTime.png)
</li>
<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/threeReplicasBytesThroughputOverTime.png)
</li>
</ul>
</details>
<br>
</li>



<li>

<h3>5 replicas</h3>
load test results:

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/fiveReplicasSummaryReport.png)
<br />


<details>
<summary>Graph report</summary>

<ul>

<li>
Ultimate Thread Group Setup

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/UserService/SpikeTest/UltimateThreadGroupSetup.png)
</li>

<li>
Transaction Per Second

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/fiveReplicasrequestoverfailure.png)
</li>

<li>
Active Threads over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/fivereplicasActiveThreadsOverTime.png)
</li>

<li>
Throughput over time

![](https://raw.githubusercontent.com/airavata-courses/Persona/Jmeter/ref/Jmeter/LandingPage/SpikeTest/fiveReplicasBytesThroughputOverTime.png)
</li>
</ul>
</details>
</li>

</ul>
</details>
</li>
</ul>


</details>

