# Goal:
* Create a draft front end page according to the UX design
* Create a gateway that communicates between microservices and front end
* Create a message broker that organize the request and communicate between microservices and front end
* Create an image upload/download microservices
* Create a metadata extracting and searching microservices
* Create a User Service microservices

# Instruction for compiling
<details>
<summary>Dependencies</summary>
<br>
<h3>Dependencies</h3>
Please make sure you have these dependencies before installing the project.
<pre>
* Node/NPM/NVM
* React
* Java
* Python 3.8
* MySQL
* Maven (included if using Eclipse)

</pre>
For detailed steps on installing the above dependencies, see the following:

- For Node and React (Option 3 recommended): https://medium.com/@kingsley.davidakindele/install-and-setup-react-js-on-ubuntu-20-04-from-scratch-a49ba20c612b

- MySQL: https://dev.mysql.com/downloads/installer/ Install the developer version which includes MySQL workbench

- For Java and Maven, we recommend using Eclipse: https://www.eclipse.org/downloads/

- Python 3.8: https://www.python.org/downloads/
</details>

<details>
<summary>User Service</summary>
<h3>User Service</h3>
<br>
This microservice is responsible for authenticating users. It maintains users' data in a MySQL database.
 
- Framework: Spring Boot
 
- Database: MySQL
 
- Language : Java
 
- running on: `http://localhost:3333`
<br>
<h3>Creating the database</h3>

Open MySQL workbench

- Click on the ![create-schema](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/diagrams/add-schema.png) button to create a schema

- Name the new schema `userservice`

- In the SCHEMAS tab, select `userservice`

- In the Query editor, execute `create table (id int, user_name text);`



<h3>Running the User Service</h3>

- Open Eclipse.

- Go to File... Import

- Select "Existing Maven Projects" and click "Next >"

- Find the UserService directory in the Persona repo

- Click "Finish"

- Click on the Run button (the green arrow)

- Make sure UserService is selected in the Package Explorer. 

- Choose "Run as > Maven build..."

- In the window that appears, enter `spring-boot:run` in Goals

- Click "Apply" and "Run"

- The UserService should now be running.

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

<details>
<summary>Front end</summary>

<h3>Front end</h3>

- Navigate to `persona-frontend` and execute `npm i`

- To start the frontend, execute `npm start`

- The frontend should start in your browser at `localhost:3000`

</details>