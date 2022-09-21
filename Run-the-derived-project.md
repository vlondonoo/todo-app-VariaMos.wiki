This page allows us to run the project that has been generated and use all the functionalities that were selected for the product.

To Start is needed  install the next tools to run the project.

### 1. Visual Studio Code or another preference text editor
Download and install Visual Studio Code -  _Select your current O.S_ : (info [here](https://code.visualstudio.com/download.)). 

### 2. npm
Install npm following the instructions from the official npm website (info [here](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)).

### 3. MySQL
Install MySQL following the instructions on the official website - _Select your current O.S_ ( info [here](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/)).

# Run the product

1. Unzip the downloaded product folder that was generated in the last section [Derivate a to-do application](https://github.com/vlondonoo/todo-app/wiki/Derive-a-to%E2%80%90do-application).
2. In the terminal place into product unzipped path (unzipped folder).
3. Install the dependencies with the command `npm install`.
4. Create the database.
To be created can go to official documentation or visiting this page [mysql-create-database](https://www.mysqltutorial.org/mysql-create-database/).

5. After creating the database, configure the constants.js file from the root of the project (placed in component_derived/constants.js) with the credentials and the database_name. For this case, the database name was created with the name **todo_express** as we see in the image below.

![image](https://user-images.githubusercontent.com/31322102/128613500-ac3474e6-1bd1-490c-876b-3101cfdc8dfd.png)



6. Save the configuration.
7. Run the project with the `npm start` command.



![image](https://user-images.githubusercontent.com/31322102/123580565-bae0d200-d79f-11eb-95f7-048788244332.png)

8. When it is up and running like in the image above, visit the URL **localhost:3000** or the IP where is running the server, which contains the application generated running.


# Product functionalities
The product functionalities are all the features that were selected or needed to generate this product. 

The project in general has three different pages.

### 1.  Home
Which describes what is the app.

![image](https://user-images.githubusercontent.com/31322102/123581046-b5d05280-d7a0-11eb-9f5b-732d9c7e6180.png)

### 2.  About

Shows the authors of the project.

![image](https://user-images.githubusercontent.com/31322102/123581231-1bbcda00-d7a1-11eb-85ad-ca9f9812a657.png)

### 3. Todos

Allows to create, delete redo and update the tasks.

![image](https://user-images.githubusercontent.com/31322102/123581382-69d1dd80-d7a1-11eb-8466-bcb07efd8e6a.png)

There is the option to orderBythitle which is the ![image](https://user-images.githubusercontent.com/31322102/123581452-94239b00-d7a1-11eb-832a-fb3051ecbab2.png) button.

Also, there is the option to upload the images and show them.

![image](https://user-images.githubusercontent.com/31322102/123581605-e1077180-d7a1-11eb-9acd-a67c19cf5e99.png)
