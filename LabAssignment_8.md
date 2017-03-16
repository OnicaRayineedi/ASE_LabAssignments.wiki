## Name: Onica Sai Prasanna Lakshmi Rayineedi

## Class ID: 80

## ASE Lab Assignment-8

### Objective:

The main aim of this assignment is to design an application using Ionic Framework, deploy in an android device, use YSLOW for testing the application and also to use at least one cordova plugin.

### Description:

This Application consists of three pages, Login, Registration and Home page. Login page allows the existing user to navigate from login page to main page. Registration form allows the new user to use the application by creating a new profile for the user. Main page is the mashup Application of two API's which are OMDB API and Google Text to Speech API. Though the Main page the user can search about any movie or Book he wants to know about and can navigate to youtube and subscene in order to view videos and download subtitles if needed by the user. Also from the Getlocation button(Plugin used) the user can retrieve his location.

### Software's and Platforms Used:

Ionic, Brackets, AngularJS, HTML, CSS, Cordova Plugin

### Web Application:

This is an IONIC Application which can work for both web and Android platforms

**Screenshots:**

**Welcome Page:**

Welcome page consists of two buttons, If the user clicks on Login he will get navigated to the Login page where he will use his credentials to Login to the application and if the user clicks on the Register the user will get navigated to the Registration page where he will fill his details in order to get started with the application

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web1.png)

**Login Page:**

* Login page consists of Username and password attributes. If the user enters correct credentials then he will get redirected to the main Home page. If the user enters wrong credentials then a pop up will be displayed on the screen stating that "Please check your credentials"

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web3.png)

* Login page with pop up displayed for wrong credentials entered

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web2.png)

**Registration Page:**

* If the user is new to the application then the user needs to be registered first in order to utilize the application. Registration page consists of First name, last name, Email ID, Username, Password and Confirm Password as attributes.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web4.png)

* After entering the details, by clicking on register the user will get registered to the application and can able to use the application. by cliking on register the user will get migrated to main home page.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web5.png)

**Home Page:**

This Home page is the mashup of two API's : OMDP and Google Text to Speech API. After entering the movie or book name the home page will use OMDP API to retrieve the data related to the Name entered. User will get the Image, Description, Date of Release, Related Tags, Similar Search Items and also watch trailer and download subtitles link if the search is regarding a movie. By clicking on the respective links the user will get navigated either to youtube or subscene websites. After retrieving the data the user can hear the speech regarding to the search of a movie or a book.Geo Location Plugin is used in this Home page where the user can click on the Geo Location button, after which he gets navigated to the google map where his location gets displayed.

* Home page consists of a Search text box where the user enters the name of the movie or a book. Description of the movie is displayed on one side and related tags are displayed on the other side

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Web%20Result-1.png)

### YSLOW: 

Performance of the application is determined using a testing tool called YSLOW. 

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Yslow1.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Yslow2.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Yslow3.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Yslow4.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/YSlow-Comp.png)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Yslow-Stats.png)

### Android Application:

The above application when deployed in an Android device

**Screenshots:**

**Welcome Page:**

Welcome page consists of two buttons, If the user clicks on Login he will get navigated to the Login page where he will use his credentials to Login to the application and if the user clicks on the Register the user will get navigated to the Registration page where he will fill his details in order to get started with the application

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Welcome.jpeg)

**Login Page:**

* Login page consists of Username and password attributes. If the user enters correct credentials then he will get redirected to the main Home page. If the user enters wrong credentials then a pop up will be displayed on the screen stating that "Please check your credentials"

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Login.jpeg)

* Login page with pop up displayed for wrong credentials entered

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20failed.jpeg)

**Registration Page:**

* If the user is new to the application then the user needs to be registered first inorder to utilize the application. Registration page consists of First name, last name, Email ID, Username, Password and Confirm Password as attributes.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Register.jpeg)

**Home Page:**

This Home page is the mashup of two API's : OMDP and Google Text to Speech API. After entering the movie or book name the home page will use OMDP API to retrieve the data related to the Name entered. User will get the Image, Description, Date of Release, Related Tags, Similar Search Items and also watch trailer and download subtitles link if the search is regarding a movie. By clicking on the respective links the user will get navigated either to youtube or subscene websites. After retrieving the data the user can hear the speech regarding to the search of a movie or a book. Geo Location Plugin is used in this Home page where the user can click on the Geo Location button, after which he gets navigated to the google map where his location gets displayed.

* Home page consists of a Search text box where the user enters the name of the movie or a book. Description of the movie is displayed on one side and related tags are displayed on the other side. Get Location button is used to retrieve the user's location through google maps

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Result-1.jpeg)

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Result%20Main.jpeg)

* By clicking on the watch trailers the user will get navigated to the youtube where he can watch the trailers and related videos regarding his search

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Youtube.jpeg)

* By clicking on the get subtitles the user will get navigated to the subscene website where he can download the subtitles in desired language for the videos regarding his search

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Android%20Sub.jpeg)

* By clicking on the Get Location button, users current location will get displayed. Here, Get Location Plugin is used in order to get the users current location.

![](https://github.com/OnicaRayineedi/ASE_LabAssignments/blob/master/LabAssignment_8/Documentation/Location.jpeg)

###References:

* http://www.tutorialspoint.com/ionic/

* http://stackoverflow.com/

* https://cordova.apache.org/plugins/

* http://yslow.org/
 




