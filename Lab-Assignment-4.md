## Objective : To create an android app using ionic framework. App should contain 2 web services and any cordova supported plugin.

### submitted by

### Member 1 : Ruthvic Punyamurtula

### Class Id : 30

### Member 2 : Navya Ramya sirisha

### Class Id : 26


***
### Features : 

**1. Login and Register Pages**

Created login and register pages in ionic framework. Validations made in JS for the register page and Login page.
On successful login, user is taken to home page.

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/login.JPG)

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/Register.JPG)

**2. Home Page**

The home page has to consist of any two web services (api) which are related to project purpose.
Application should have a cordova plugin installed and supported by the app. 
Here we have put bar code scanner, image finder based on location and image classifier.

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/Home.JPG)

Image finder

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/finder.JPG)

Image Classifier

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/classify.jpeg)

Code snippet for classifier is shown below

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/classify_code.JPG)

**3. Test case**

Installed karma - jasmine frame work into project to run unit tests

Note : In case karma fails to install, remove any http proxy set to the node.

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/Karma_install.JPG)

**4. Cordova plugin**

Installed cordova camera plugin and geo-location to support the api as well as bar code scanner.

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/Scan.png)

read bar-code is displayed in the alert

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/barcode_result.JPG)

**5. Performance using Yslow**

Added yslow extension to chrome and ran the performance test

![](https://github.com/Ruthvicp/CS5551_team_11-2_labassignments/blob/master/LabAssignment4/Documentation/Yslow.JPG)

**6. Deployed to Android device and also to the android emulator**

The same is covered in the above screen shots

**7. Good UI**

* Created login and register pages and added css styles and JS input validations

* image finder uses vertical frames and filtering option

* barcode scanner uses alert to display the read code

