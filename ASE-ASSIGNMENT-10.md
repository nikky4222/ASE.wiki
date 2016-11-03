###ASE ASSIGNMENT 10<BR>
Name:Nikitha<br>
ClassId:22<br>
###Question<br>
1)Create REST services for CRUD operation in MongoDB<br>
2)Use this REST services and create Web Application which should have following features:<br>
      3)User can sign up or login<br>
      4)After signup/login, in next page display all the users and details of user<br>
      5)Provide options for update or delete user data<br>
6)Deploy your application on to Amazon instance and share the URL.<br>
###MongoDB CRUDE Operation<br>
CRUD stands for create, read, update, and delete. These terms are the foundation for all interactions with the database. An<br> introduction to the MongoDB data model as well as queries and data manipulations. The core documentation of query and<br> data manipulation.<br>
A main page has been created with a login and register button.The user will be redirected to corresponding pages based on his choice<br>
###MainPage Screenshot<br>
  <img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/main.png" width="550"/><br>
If the user clicks the login page he will will be redirected to login page<br>
###LoginPage Scrrenshot<br>
  <img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/login1.png" width="550"/><br>
The user will enter the username and password.And the details are stored in the MongoDB<BR>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/login2.png" width="550"/><br>
Next the user clicks the register page and he is directed to the register page.<br>
###RegisterPage Screenshhot<br>
  <img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/register.png" width="550"/><br>
Then the user will enter the details that needs to be updated<br>
  <img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/register2.png" width="550"/><br>
Then the details will be added to the mongodb<br>
  <img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/mongo.png" width="550"/><br>
After sucessfully registration the user will be directed to the home page where a table is displayed to show the
added details in the registration page.<br>
###HomePage Screenshot<br>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/update.png" width="550"/><br>
Next the user can update the tuples in the table based on the FirstName which is considered as an unique id and the updated tuples are reflected in the tuple.<br>
###UpdateTable Screenshot
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/update1.png" width="550"/><br>
A sucessful update will give the below screenshots and will be reflected back in the table
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/updatesucess.png" width="550"/><br>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/updatesucessimg.png" width="550"/><br>
Next Similaryly the user can delete a tuple based on the name.Here the name Ron is specified<br>
###DeleteTable Screenshot
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/delete.png" width="550"/><br>
After sucessful operation the entire tuple is deleted.<br>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/deletesuccwess.png" width="550"/><br>
Now after the successful operation the tuple isnt available in the table<br>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/afterdelete.png" width="550"/><br>
Then the Node js folder is deployed in Amzaon aws<br>
<img src="https://github.com/nikky4222/ASE/blob/master/LAB10/Documentation/aws.png" width="550"/><br>
###Link:http://hermonie.6uievi9xth.us-west-2.elasticbeanstalk.com/








