Login to Amazon Linux Instance from putty
-----------------------------------------
Login to the 64 bit Amazon Linux instance. For the security group you need to add a "Custom TCP Rule" for 8080 port and 3306 port (mysql) to allow traffic.
Generate an Elastic IP and assign it to your instance where you want to deploy.

Install jdk 1.8
----------------
    yum install java-1.8.0
    alternatives --config java   (choose the number for the jdk-1.8.0)
    java -version
    whereis java

Install Maven
-------------
    sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
    sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
    sudo yum install -y apache-maven
    mvn --version

    mvn archetype:generate -DgroupId=com.mavenproj.webapp -DartifactId=webapptest -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false

Install tomcat 8 
-----------------
    yum install tomcat8 tomcat8-webapps tomcat8-admin-webapps
    service tomcat8 start /* To start the server */
    service tomcat8 status /* To check status of the server */
    service tomcat8 stop  /* To stop the server */
    service tomcat8 restart /* To restart the server */
    Go to http://<ElasticIP>:8080/  
       ex: http://52.7.198.214:8080/ It should show the tomcat home page.
    
MYSQL installation
---------------------
    yum install mysql mysql-server
    add port=3306 under [mysqld]section in /etc/my.cnf
    service mysqld start
    Note: initially the user id root has no password. So you can login by just typing mysql on command prompt. 
    Below are steps to update the root password. 
    shell> mysql -u root
    mysql> UPDATE mysql.user SET Password = PASSWORD('new_password') WHERE User = 'root';
    mysql> FLUSH PRIVILEGES;

Deploying .war file
-------------------
    1) Copy the .war file on to tomcat8 server at location - /usr/share/tomcat8/webapps/
    2) Restart tomcat to deploy the war - service tomcat8 restart
    ) Check http://52.7.198.214:8080/ shows the Tomcat home page
    4) You are all set now !

SQL Dump and Commands
----------------------
    user id - root
    password - new_password
    
    DROP DATABASE IF EXISTS `groceryappdb`;
    CREATE DATABASE IF NOT EXISTS `groceryappdb`;
    use groceryappdb;

    DROP TABLE IF EXISTS `item`;

    CREATE TABLE `item` (
      `id` bigint(20) NOT NULL AUTO_INCREMENT,
      `itemname` varchar(255) NOT NULL DEFAULT 'misc' unique,
      `price` tinyint(1) DEFAULT 0,

      PRIMARY KEY (`id`)
     ) AUTO_INCREMENT = 1001;

    insert into item values (1001, 'spinash', 10.00);
    insert into item values (1002, 'tomatoes', 20.00);
    insert into item values (1003, 'potatoes', 30.00);

    select * from item;
 
REST APIs
---------------
     GET: /* Fetches items by item ID */
     http://52.7.198.214:8080/GroceryApp/itemservice   /* Gives all items */
     http://52.7.198.214:8080/GroceryApp/itemservice/getitem/1001
     http://52.7.198.214:8080/GroceryApp/itemservice/getitem/1002

     POST: /* Inserts a new item passed as JSON format in the BODY */
     http://52.7.198.214:8080/GroceryApp/itemservice/putitem
        {
           "itemName": "potatoes",
           "price": "20"
        }

     PUT: /* Updates an existing item with the values passed as JSON format in the BODY */
     http://52.7.198.214:8080/GroceryApp/itemservice/updateitem/spinash
        {
           "itemName": "spinashz",
           "price": "35"
        }

     DELETE: /* Deletes an existing item */
     http://52.7.198.214:8080/GroceryApp/itemservice/deleteitem/spinashz

     Deployed on AWS as docker container using tutum
     http://app.webap-mysql-stack.pvdevops.svc.tutum.io/GroceryApp/itemservice

GIT commands
-------------------------
    cd /c/Myprojects/GroceryApp
    git init .
    git add -A
    git commit -m "Updated version"
    git remote add origin https://github.com/pvdevops/groceryapp.git
    git push -u origin master

    /* committing a changed file */
    git add pom.xml
    git commit -m "Added properties to pom.xml"
    git remote add origin https://github.com/pvdevops/webapptest.git
    git push origin master
    
    git remote -v  /* View current remotes */
    git remote rm origin /* to remove origin link */

    "C:\Program Files\Git\bin\sh.exe" -login -i /* log in to GIT Bash Shell from cmd.exe */

    /* GIT access using SSH instead of HTTPS */
    Every user needs to have ssh public/private key generated locally and added to github.com to be able to 
    access github repositories using SSH.    
    Refer: https://help.github.com/articles/generating-an-ssh-key/  
    Note: One can set up the git user ssh key using GIT GUI on Windows as well:
          Start -> Git GUI > Help > Show SSH Key > Generate Key (Do not give any passphrase) 
                           > Copy the key to clipboard 
          Go to github.com Account > Settings > SSH Keys > Add SSH Key (paste the key you copied to clipboard)
      
    /* Run below in git bash shell to avoid entering username/password on git push */
    git config --global user.name "pvdevops"
    git config --global user.email "pvdevops@gmail.com"

    /* Postbuild script in jenkins for pushing the .war file to github */
    Note: First run Jenkins service as the currently logged in user. By default jenkins runs as default system user - a Local System Account (C:\Windows\SysWOW64\config\systemprofile).
          On Windows Start > services > Jenkins > Right Click > Properties > LogOn tab > This account
          Here put the values as in: echo %USERDOMAIN%\%USERNAME%  example: ANITAPC\Welcome 
          
    cd "C:\MyProjects\dockertestapp\"
    xcopy "C:\Program Files (x86)\Jenkins\workspace\webapptest-build\target\webapptest.war" "C:\MyProjects\dockertestapp\" /s /y
    git config --global user.name "pvdevops"
    git config --global user.email "pvdevops@gmail.com"
    git add webapptest.war
    git commit -m "Updated war file"
    git remote add dockertestapp git@github.com:pvdevops/dockertestapp.git 
    git push dockertestapp master
   
   Some useful links for setting up "jenkins git ssh key windows"
     http://filipin.eu/2011/10/21/jenkins-windows-and-git.html
     http://computercamp-cdwilson-us.tumblr.com/post/48589650930/jenkins-git-clone-via-ssh-on-windows-7-x64
     http://opensourcetester.co.uk/2013/06/28/jenkins-windows-ssh/
     http://antagonisticpleiotropy.blogspot.com/2012/08/running-jenkins-in-windows-with-regular.html


Dockerizing Application
-----------------------

   /* docker-compose.yml for tutum Stack */
   app:
     image: 'pvdevops/dockertestapp:latest'
     links:
       - db
   ports:
     - '80:8080'
   db:
     image: 'pvdevops/mysqlservice:latest'
     expose:
       - '3306'

   The pvdevops/dockertestapp image can be ran on a container with the host port 8090 mapped to the container exposed port    of 8080. Check if it is successfully deployed on the host 52.0.228.60 using below URL's: 
   http://52.0.228.60:8090/sample   /* for the sample.war file *.
   http://52.0.228.60:8090/webapptest   /* for the webapptest.war file *.

   End-To-End Integration: 
        Github:WebHooks/Service -> Docker Automated Build:Webhooks -> tutum(node->services->Triggers)

HTTP Status Codes
-----------------
    http://www.restapitutorial.com/httpstatuscodes.html

JAX-RS ResponseStatus values
-----------------------------
    javax.ws.rs.core.Response.Status 
    http://docs.oracle.com/javaee/6/api/javax/ws/rs/core/Response.Status.html


Credentials on to the box 52.7.198.214
----------------------------------------------------------
vinay / srinivasiyer
usha / dhanalakshmi

Need to add publick keys to the box for these id's. 


SSH Private key publick key setup
-----------------------------------------------------
https://www.linode.com/docs/security/use-public-key-authentication-with-ssh


Links to work on later
=================

http://www.inkthemes.com/how-to-map-elastic-ip-address-of-amazon-ec2-with-the-domain-name/


http://coenraets.org/blog/2011/11/set-up-an-amazon-ec2-instance-with-tomcat-and-mysql-5-minutes-tutorial/


Spring-Hibernate-MySQL
------------------------
http://websystique.com/springmvc/spring-4-mvc-and-hibernate4-integration-example-using-annotations/

https://www.youtube.com/watch?v=D_TsRKSGqAo - Sudipta 

*Maven - https://books.sonatype.com/m2eclipse-book/reference/repository-sect-repo-view.html

Cloud Formation
-----------------
Template for Tomcat - http://callistaenterprise.se/blogg/teknik/2013/01/17/set-up-a-tomcat-server-on-aws-using-cloudformation-2/
