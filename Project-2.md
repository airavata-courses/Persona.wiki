# Goal:
* Create a draft front end page according to the UX design
* Create a gateway that communicates between microservices and front end
* Create a message broker that organize the request and communicate between microservices and front end
* Create an image upload/download microservices
* Create a metadata extracting and searching microservices
* Create a User Service microservices

# Instruction for compiling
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
* create a database with name: userservice
* configure user and password of MySQL application.yml
* change the classpath of credentials.json in the application configuration file
* mvn clean install
* mvn spring-boot:run
* once the api has been started, click the verification code URL in the console and verify with the credentials provided in the application.yml
</pre>
</details>

<details>
<summary>Metadata Extraction</summary>
<br>
This microservices is responsible for extracting metadata from images and store the metadata into the database, also search through input information in the database
<br><br>
* Framework: Flask
<br>
* Database: MYSQL
<br>
* Language : Python 
<br>
* running on: http://127.0.0.1:5000/
<br>
<br>
<pre>
Steps to run
* pip install -r requirements.txt
* py ./hello.py
</pre>
</details>