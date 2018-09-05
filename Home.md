Welcome to the myauth wiki!

<h2>Muauth is the simple and lightweight authentication and authorization system/library for CodeIgniter 3x</h2>
<br>
### How to use  it ?

1. Copy the myauth folder in the third party folder.

2. Autoload the package and library in autoload.php 

&bnsp;&bnsp;&bnsp; * $autoload['packages'] = array(APPPATH.'third_party/myauth'); <br>
&bnsp;&bnsp;&bnsp; * $autoload['libraries'] = array('myauth' , 'form_validation' , 'session'); <br>
&bnsp;&bnsp;&bnsp; * $autoload['helper'] = array('url' , 'form'); <br>

3. Copy the Auth.php controller from myauth controllers folder and copy it to your application controllers folder.

4. Import the myauth.sql to your mysql database.

Note - For using the reset pasword functionality, please make sure you have correctly configured the email settings.

You can do so by adding email.php in application/config folder.

   
    
 



 



