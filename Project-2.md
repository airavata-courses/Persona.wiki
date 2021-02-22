<details>
<summary>Code Setup</summary>
<br>
Dependecies
<br><br>
Please make sure you have these dependencies before installing the project.
<pre>
* Node/Npm
* Java
* Python 3.8
* SQL
* Maven
</pre>
</details>

<details>
<summary>User Service</summary>
<br>
This microservices is responsible for authenticating user and also it maintains users data in MYSQL database
<br><br>
* Framework: Spring Boot
<br>
* Database: MYSQL
<br>
* Language : JAVA
<br>
* running on: http://localhost:3333
<br>
<br>
<pre>
Steps to run
* import imageservice
* mvn clean install
* mvn spring-boot:run
</pre>
</details>

<details>
<summary>Image Service</summary>
<br>
This microservices is responsible for uploading/downloading images in Google Drive and also it maintains in MYSQL database
<br><br>
* Framework: Spring Boot
<br>
* Database: MYSQL
<br>
* Language : JAVA
<br>
* running on: http://localhost:2222
<br>
<br>
<pre>
Steps to run
* import imageservice
* mvn clean install
* mvn spring-boot:run
</pre>
</details>