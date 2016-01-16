Login to Amazon Linux Instance from putty
-----------------------------------------
Login to the 64 bit Amazon Linux instance. For the security group you need to add a "Custom TCP Rule" for 8080 port and 3306 port (mysql) to allow traffic.
Generate an Elastic IP and assign it to your instance where you want to deploy.

Install jdk 1.8
----------------
    yum install java-1.8.0
    alternatives --config java   (choose the number for the jdk-1.8.0)

Install tomcat 8 
-----------------
    yum install tomcat8 tomcat8-webapps tomcat8-admin-webapps
    service tomcat8 start /* To start the server */
    service tomcat8 status /* To check status of the server */
    service tomcat8 stop  /* To stop the server */
    service tomcat8 restart /* To restart the server */
    Go to http://<ElasticIP>:8080/  
       ex: http://52.7.198.214:8080/ It should show the tomcat home page.
    
    Note: you need to upload your .war file at /usr/share/tomcat8/webapps/
             and then restart tomcat to deploy the war:
             service tomcat8 restart 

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
      `itemname` varchar(255) DEFAULT 'misc' unique,
      `price` tinyint(1) DEFAULT 0,

      PRIMARY KEY (`id`)
     ) AUTO_INCREMENT = 1001;

    insert into item values ('1000', 'spinash', '10.00');
    insert into item values ('1001', 'tomatoes', '20.00');
    commit;
    select * from item;
 
Rest APIs
---------------
     http://52.7.198.214:8080/GroceryApp/getitems/1000
     http://52.7.198.214:8080/GroceryApp/getitems/1001

     http://52.7.198.214:8080/GroceryApp/itemservice/getitem/1001
     http://52.7.198.214:8080/GroceryApp/itemservice/putitem
        {
           "itemName": "potatoes",
           "price": 15
        }

GIT commands
-------------------------
    cd /c/Myprojects/GroceryApp
    git init .
    git add -A
    git commit -m "Updated version"
    git remote add origin https://github.com/pvdevops/groceryapp.git
    git push -u origin master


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
