## Name: Onica Sai Prasanna Lakshmi Rayineedi

## Class ID: 80

## ASE LAB ASSIGNMENT - 10

## Objective:

The main objective of this assignment is to develop A REST service for CRUD Operation in MongoDB. Here, an application is designed with Login page of Admin, Registration page for students, and finally Home page where Admin can see all the registered student details and has the permission to update or delete the student record. Finally this Application is deployed in Amazon Web Services.

## Software's and Tools used:

MongoDB, Webstorm, HTML, CSS, NodeJS, AWS

## Description:

CRUD Operations are performed in MongoDB using REST Service. This web Applications contains mainly three pages Login page, Registration page and the Home page.

* Login page consists of Username and Password attributes of Admin, after successful login Admin will be navigated to Home page where student details are fetched from the MongoDB.

* Registration page consists of First Name, last Name, email, marks and grade attributes. Here Admin can Add Student details to the MongoDB. He can also view the details of all the students by clicking on All Student Details.

* Home Page consists of Students details and Update, delete functions by using which Admin can Update or delete the Student details

RAR File:

Finally, This Application is deployed in AWS. A link which is generated after deployment enables the public view of the application.

### Screenshots of AWS:


### Login Page of ADMIN:

Login page consists of Username and Password attributes of Admin, after successful login Admin will be navigated to Home page where student details are fetched from the MongoDB.

### Screenshots:

* Main Login Page:

* Entering Details in Login Page:

MongoDB connection is made using MONGO-URL: mongodb://ASEDB:Ase1234@ds035613.mlab.com:35613/grocery_database). If there are no details then null values are displayed in Home screen. 

* MongoDB Sscreenshots:

when there are no details:

After Admin adding the details of students, the student details are stored in MongoDB  and are displayed on HomeScreen.

### Registration Page:

Registration page consists of First Name, last Name, email, marks and grade attributes. Here Admin can Add Student details to the MongoDB. He can also view the details of all the students by clicking on All Student Details.

### Screenshots of Registration page:



These details after adding to student table they get stored in Mongo-DB

Details which are stored in MongoDB are later displayed in Home page which can be viewed, updated or deleted by the Admin after successful login.

### Home Page: 

Home Page consists of Students details and Update, delete functions by using which Admin can Update or delete the Student details

### Screenshots of Home Page:

* Main Home Page: 

* Deleting Student Details: 

Student ID acts as a primary key in order to delete a Particular student Details.

After Successful Deletion Home page will get redirected to a page where a message will get displayed stating the successful deletion.

* Updating Student Details:

Apart from adding new students, admin can update the student details too. The updated details will be stored in Mongo DB and the same in displayed in Home Screen also.

* Home page Before updating the Details:

* After Successfully updating the details:

* Updated student records:

### References:

* https://mlab.com

* https://aws.amazon.com/

* http://stackoverflow.com












  
 

