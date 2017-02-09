## Lab Assignment-3

### _Name: Onica Sai Prasanna Lakshmi Rayineedi_

### _Class ID: 80


**Objective of This Assignment:**

The main aim of this Assignment is to create a Mashup Application which integrates two different API's, along with the OAuth Application which enables the user to login with different social media networks. The Two API's used are Speech to text API and Alchemy API, Speech-to-text API is used in order to retrieve the speech input given by the user to text and Alchemy API is used to produce the Sentiment Analysis of the text submitted.

**Description:**

### 1.a.Login and Registration:

Login page is a platform where a user can use his credentials to login and a new user can create his own profile in order to get redirected to the Home page where mashup web Application is available for user

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Login.png)

By clicking on Register button the user will be redirected to Registration page, where all the basic Information regarding user is collected and a new account for the user is created.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Registration.png)

Parameters such as User name and Password given by the user while registration is saved in Local storage. These parameters are compared with the credentials given by the user while using Login page, If the parameters match with the information stored in Local Storage then an alert pops up stating that Login is Successful and if the parameters do not match then an alert pops up stating that check Login Details.

**Local Storage:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/LocalStorage.png)

**Login Validation:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Login%20Validation.PNG)

### b.OAuth Login:

The user can use Social Logins such as facebook and Google+ in order to get redirected to the web Application. By clicking on Facebook and Google plus buttons underneath the register button the user will be redirected to the main application.

In order to utilize Social Logins, the user should hold or create a developer account for both Facebook and Google plus. app_ID is generated for Facebook account and Client_Id, Client_secret are generated for Google Plus account. These Id's are later on added to the get URl of facebook and Google Plus.

If the user clicks on the Facebook button a Facebook login window is generated where the user needs to provide his Credentials for Facebook login in order to get redirected for the Home page which consists of Mashup Application.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/FB%20Login.png) 

User should enter his credentials of Facebook in order to utilize Mashup Application

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/FB-Log.png)

If the user clicks on the google Plus button a Google Login window is generated where the user needs to provide his Credentials for Google plus login in order to get redirected for the Home page which consists of Mashup application.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/G%2B%20Login.png)

### 2.Mashup Application:

The user will be redirected to the Home page (which consists of Mashup Application) after successful login.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Home.png)

* This Mashup application is created with Speech to text API and Alchemy Sentiment API(Knowledge Service API)
* Speech for which the user wants to know the sentiment is recorded, by the user, on clicking the microphone button located on the top right.
* After recording the speech by clicking on the button "Click here to find Sentiment Analysis" details of sentiment analysis are retrieved.

**Positive Response:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Positive%20Result.png)

**Neutral Response:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Neutral%20Result.png)

**Negative Response:**

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Negative%20Result.png)

if the Microphone is disabled on the browser, then a warning message is displayed on the screen.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/permission-1.png)

### 3.Wireframes:

**Login:** 

Username and password are parameters passed to the Login page. Login using OAuth2.0 is also incorporated along with sign-in and Registration buttons. If the user chooses Conventional login or Facebook login or Google+ login the page redirects to Home page 

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Wirerframe-Login.PNG)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Wireframe-login1.PNG)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Wireframe-login2.PNG)

**Registration:**

The new user needs to fill out the registration form in order to redirect to the Home Page.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Wireframe-Register.PNG)

**Mashup Application:**

The user redirects to the Mashup web application after successful login to the page. Speech given by the user is converted into text using Speech-to-text API and the sentiment analysis data of text is fount using a knowledge service API that is Alchemy Sentiment API. Later on, the results are displayed

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_3/Documentation/Wireframe-Home.PNG) 








