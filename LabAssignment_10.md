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

https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Source/MongoRestApplication.zip

Finally, This Application is deployed in AWS. A link which is generated after deployment enables the public view of the application.

AWS link: http://sample-env.d8rpnbaxy3.us-west-2.elasticbeanstalk.com/ 

### Screenshots of AWS:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/AWS1.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/AWS2.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/AWS.PNG)

### Login Page of ADMIN:

Login page consists of Username and Password attributes of Admin, after successful login Admin will be navigated to Home page where student details are fetched from the MongoDB.

### Screenshots:

* Main Login Page:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/empty%20login%20page.JPG)

* Entering Details in Login Page:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/login%20page%20admin.JPG)

MongoDB connection is made using MONGO-URL: mongodb://ASEDB:123456@ds151450.mlab.com:51450/aselab. If there are no details then null values are displayed in Home screen. 

* MongoDB Sscreenshots:

when there are no details:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/EmptyMLab.PNG)

After Admin adding the details of students, the student details are stored in MongoDB  and are displayed on HomeScreen.


### Registration Page:

Registration page consists of First Name, last Name, email, marks and grade attributes. Here Admin can Add Student details to the MongoDB. He can also view the details of all the students by clicking on All Student Details.

### Screenshots of Registration page:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/empty%20register%20page.JPG)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/Reg%20table.PNG)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/details%20Reg.PNG)

**These details after adding to student table they get stored in Mongo-DB**

**With One User:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/with%20one%20user.JPG)

**With Second User:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/with%20second%20user.JPG)

**With Another User:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/adding%20another%20user.JPG)

Details which are stored in MongoDB are later displayed in Home page which can be viewed, updated or deleted by the Admin after successful login.

### Home Page: 

Home Page consists of Students details and Update, delete functions by using which Admin can Update or delete the Student details

### Screenshots of Home Page:

* Main Home Page: 

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/to%20view%20all%20students.JPG)

* Deleting Student Details: 

Student ID acts as a primary key in order to delete a Particular student Details.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/to%20delete.JPG)

After Successful Deletion

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/result%20after%20deletion.JPG)

Home page will get redirected to a page where a message will get displayed stating the successful deletion.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/deletesucess.png)

* Updating Student Details:

Apart from adding new students, admin can update the student details too. The updated details will be stored in Mongo DB and the same in displayed in Home Screen also.

* Home page Before updating the Details:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/to%20update.JPG)

* After Successfully updating the details:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/updatesucess.png)

* Updated student records:

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_10/Documentation/updated.JPG)

### References:

* https://mlab.com

* https://aws.amazon.com/

* http://stackoverflow.com












  
 

