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

- For Node and React (Option 3 recommended if using Linux/MacOS): 

- - https://medium.com/@kingsley.davidakindele/install-and-setup-react-js-on-ubuntu-20-04-from-scratch-a49ba20c612b 

- - https://www.robinwieruch.de/react-js-windows-setup

- MySQL: https://dev.mysql.com/downloads/installer/ Install the developer version which includes MySQL workbench

- For Java and Maven, we recommend using Eclipse: https://www.eclipse.org/downloads/

- Python 3.8: https://www.python.org/downloads/
</details>

<details>
<summary>MySQL Database</summary>

<h3>Creating the database</h3>

Open MySQL workbench

- Click on the ![create-schema](https://raw.githubusercontent.com/airavata-courses/Persona/main/ref/diagrams/add-schema.png) button to create a schema

- Name the new schema `userservice`

- In the SCHEMAS tab, select `userservice`

- In the Query editor, execute `create table (id int, user_name text);`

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


<h3>Running the User Service</h3>

- Open Eclipse.

- Go to File... Import

- Select "Existing Maven Projects" and click "Next >"

- Find the UserService directory in the Persona repo

- Click "Finish"

- Open the file `application.yml` in `src/main/resources`

- Make sure the url port, username, and password match your MySQL credentials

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
This microservice is responsible for uploading/downloading images to Google Drive. It also maintains the MySQL database.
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

- Open Eclipse.

- Go to File... Import

- Select "Existing Maven Projects" and click "Next >"

- Find the ImageService directory in the Persona repo

- Click "Finish"

- Open the file `application.yml` in `src/main/resources`

- Make sure the url port, username, and password match your MySQL credentials

- Click on the Run button (the green arrow)

- Make sure ImageService is selected in the Package Explorer. 

- Choose "Run as > Maven build..."

- In the window that appears, enter `spring-boot:run` in Goals

- Click "Apply" and "Run"

- The ImageService should now be running.
</details>

<details>
<summary>Metadata Extraction Service</summary>
<br>
This microservice extracts metadata from images and stores the metadata in the database. It can also perform database searches based on metadata.
<br><br>
* Framework: Flask
<br>
* Database: MySQL
<br>
* Language : Python 
<br>
* running on: http://127.0.0.1:5000/
<br>
<br>

Steps to run

- Navigate to `/MetadataExtraction`

- `pip install -r requirements.txt`

- `py ./hello.py`

Note: If running on Linux or MacOS, you will need to install exiftool here: https://exiftool.org/

</details>

<details>
<summary>Front end</summary>

<h3>Front end</h3>

- Navigate to `persona-frontend` and execute `npm i`

- To start the frontend, execute `npm start`

- The frontend should start in your browser at `localhost:3000`

</details>