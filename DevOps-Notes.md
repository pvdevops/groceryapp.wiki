SVN Commands (1.8)
------------------
Every svn repository has three folders - branches, tags, trunks
svn checkout
svn list
svn revert 
svn status
svn commit
svn help revert
svn diff <file name>
svn add
svn info
/* svn copy - to copy from one branch to another branch or tags ot trunks */
svn copy <src> <dest> -m <comments? 
svn export/import
svn lock/unlock
svn mv /* renmae */
svn mkdir lib
svn switch /* switch to another branch */
svn merge r9:r34 <src> <dest>
svn blame

bfs/hooks/ has post/pre-commit, lock, revprop-change, unlock.tmpl, 
               start-commit.tmpl

bfs/hooks/ 

svnadmin create healthcare --fs-type fsfs /* creates a repository */
svnadmin dump /c/SVN/Repositaries/bfs/ > c/SVN/bfs.dump /* dumps all revisions of a repository */

svadmin create bfs
svadmin load bfs/ < /c/SVN/bfs.dump
svadmin load healthcare/ < /c/SVN/bfs.dump

svnadmin hotcopy healthcare /c/SVN/hcare /* copy of whole dir to dir */
svnadmin list-dblogs /* displays logs for Berkeley DB and not FSFS DB */


Visual SVN - http://www.visualsvn.com/server/download/

First you need to download and install Java to run Eclipse on your computer.

http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
http://java.com/en/download/manual.jsp
 
You can download Eclipse (Eclipse IDE for Java EE Developers) from below url.

http://www.eclipse.org/downloads/
 
Unzip it and send shortcut to the desktop. 

unzip svn plugins and place all svn plugins in eclipse/plugins folder.
 
Open Eclipse, start working with it...

sample project can be downloaded using below link

GIT (1.8)
----------

blob and secure hashes SHA1.

master branch(GIT) = trunk (subversion) = head (CVS)
Tag is a meaningful name for a specific version in the repository. Its immutable. Used for PROD.
.git/refs/heads/master has head branches
.git/config file has GIT URL

sudo apt-get install git-core
git config --list  ~/.gitconfig and /etc/gitconfig
git config --global user.name "Jerry Mouse"
git config --global user.email "jerry@email.com"


$$>>git --bare init  /* Create a repository */
ls
branches config description HEAD hooks info objects refs

git log -2 /* latest commit ID */
git status -s
git diff
git remote add origin /* Add original version to local repository */
git push origin master /* copies repository over to the server */
git clone gituser@git.server.com:<reponame>.git /* creates instance of the repositry */
git pull /* copies the changes from a remote repository to local. It slike Update in SVN */
git add string.c
git commit -m "String Ops" string.c /* commits to local repository */
git mv

git stash /* pushes to a stack */
git stash list
git stash pop /* pops off the stack */

git rm /* deletes file from staging area */
git checkout /* undo delete */
git checkout HEAD -- string_operations.c /* Undo ADD operation */
git reset --soft HEAD~  /* Reset the HEAD pointer back by one position */
git reset --mixed HEAD /* Reverts those changes from the staging area which have not been committed  */
git reset --hard HEAD  /* It will clear the staging area. It will reset the HEAD pointer to the 
                          latest commit of the specific commit ID and delete the local file changes too. */

git tag -a 'Release_1_0' -m 'Tagged basic string operation code' HEAD
git tag -d Release_1_0
git push origin tag Release_1_0
git show Release_1_0

git format-patch -1 /* patch the last commit operation */
git apply <patch_ID.patch> /* any one else can use this patch to perform similar operation */


git branch new_branch
git branch /* list branches */
git checkout new_branch /* switch to new branch */
git checkout master /* switch back to master branch */
git merge new_branch /* merge new_branch */
git branch -D new_branch /* Delete the branch */
git branch -m new_branch wchar_support /* Re-name a branch */

github server at github.com /* Create an account */
git remote add origin https://github.com/<projectname>/<repo_name>.git
git push -u origin master


Commands to add a new project/folder to GIT
-----------------------------------------------
first login to github.com and create a repository by name myfirstapp.

cd ~/myapp/
git init
git add -A
git commit -m "Initial version"
git remote add oigin git@github.com:username/myfirstapp.git  /* creare an alias for the remote repository which is "git@github.com:username/myfirstapp.git" */
git push -u origin master

Importing .git from external repository to github repository  
        git clone --bare https://githost.org/extuser/repo.git
        # Makes a bare clone of the external repository in a local directory
        cd *repo.git*
        git push --mirror https://github.com/ghuser/repo.git
        cd ..
        rm -rf repo.git
        Ref URL: https://help.github.com/articles/importing-a-git-repository-using-the-command-line/

STASH(3.11)
------------
Stash is the Git repository management solution developed by Atlassian. 

Install the tar.gz 
<Stash installation directory>/bin/setenv --> export STASH_HOME="/home/username/stash-home"
<Stash installation directory>/conf/server.xml -> move this file to STASH_HOME

start/stop stash on a machine
   service atlstash status
   service atlstash stop
   service atlstash start
   <Srash install dir>/bin/start-stash.sh
   <Srash install dir>/bin/stop-stash.sh
URL:
https://stash.mycompany.com  
http://localhost:7990

git clone <stashURL>/git/projectname/<reponame>.git /* creates instance of the repositry */


ANT (1.9.6)
------------
Ant is a java build tool used to package application
download from ant.apache.org site. Apache ANT tar.gz file.

set env variables like ANT_HOME, CLASSPATH and PATH

ant build.xml

ant -f deploy.xml <target name>
ant -d or ant -v for debug

Ant Tasks: 
<property name="base.dir"
         file="build.properties"
         environment="env"
    <entry key="" value="" />
</property>

<path id="project_classpath">
 pathelement path="${env.CLASSPATH}"
 <fileset dir="lib">
   <include name="*/*.jar"
 </fileset>
</path>

A project has multiple targets. Target can have multiple tasks. Task is a single unit of execution. Target is collection of tasks. Collection of targets is project.
<project name="MyAntProj" basedir="." default="mytarget" >  
  <target name="start" depends="init,clean,compile,stop" if="file.status"
   <javac srcdir="src" destdir="build/classes" class_path="xyz.jar" >
   <jar destdir="${jar.dir}" jarfile="myweb.jar" basedir="" inclludes="" excludes="" />
   <war destfile="gui.war" webxml="web.xml" <lib dir="" /> <classes dir="./web" />

   /* EXEC */

   <exec executable="run.exe" 
     <arg value="" />
     <arg value="" />
     <arg line="" />
   </exec>
  </target>


  /* UNITTEST & FORK */

  <target name="unittest">
    <junit fork="true" forkmode="perTest" haltonfailure="true" printsummary="true">
      <test name="com.tutorialspoint.UtilsTest"/>
   </junit>
  </target> 


  /* TASK DEF */

  <taskdef name="install"
    classname="org.apache.catalina.ant.InstallTask">
    <classpath refid="catalina-ant-classpath"/>
  </taskdef>
  <target name="reload" description="Reload application in Tomcat">
     <reload url="${tomcat.manager.url}"
     username="${tomcat.manager.username}"
     password="${tomcat.manager.password}"
     path="/${name}"/>
  </target>


  /* ANT task */
  <ant antfile="subproject/property_based_subbuild.xml">
     <property name="param1" value="version 1.x"/>
     <property file="config/subproject/default.properties"/>
  </ant>

  /* AntCall Task */
  <target name="default">
    <antcall target="doSomethingElse">
      <param name="param1" value="value"/>
    </antcall>
  </target>

  /* SCP & SSH */

  <scp file="myfile.txt" todir="user@somehost:/home/chuck" password="password"/>
  <sshexec host="somehost" username="dude" password="yo" command="touch somefile"/>

  /* CVS */

  <cvs dest="${ws.dir}" command="update"/>
  <cvs command="-q diff -u -N" output="patch.txt"/>
  <cvs output="patch">
    <commandline>
        <argument line="-q diff -u -N"/>
    </commandline>
  </cvs>


</project>

<tstamp prefix="start" >
  <format property="TODAY_08" pattern=

<condition property="file.status">
 <available file="war" type="dir" />
</condition>

<copy file="" tofile="" todir="" />
<copy todir="dest" failonerror="false" >
  <fileset dir="copydemo">
   <patternset refid="java.src.files" />
    <include name="*/*.java"
    <exclude name="*/*.xml" />
  </fileset>
</copy





delete, mkdir, jar, 
zip
mkdir dir="war"
echo
antcall target="start"
ant anfile="deploy.xml" target="stop"
available 

<parallel>
  <javac fork=true />
  <java fork=true failonerror="yes" classname="NotifyAdministrator" />

<sequential>
           
comments - <!-- >

References exaples:
http://www.java2s.com/Code/Java/Ant/Pathwithpathelement.htm



Jenkins (1.619)
----------------
jenkins-ci.org
hudson-ci.org
java -jar hudson-3.2.2.war --httpPort=2014
java -jar jenkins-1.619.war --httpPort=8080 /* default port */

jenkins.xml - has configuration details like the port number.
services.msc in windows

https://jenkinsserver:8080/
  Manage Jenkins -> Configure System
                 -> Configure Global Security -> Secutity Realm (LDAP or Jenkins own user database); Authorization (Project based Matrix Authorization strategy)
                 -> Manage Plugins
                 -> Manage Users
                 -> Manage Nodes /* for master / slave set up */

Telebanking -> Configure -> Post Build Activity; Build Periodically; Poll SCM; Discard Old Builds; Build Triggers for configuring Upstream and Downstream jobs;
                            Enable project based security; The project is parameterized (like build.properties)
                            Disbale build; 

C:\Jenkins\jobs\TeleBanking\builds\
C:\Jenkins\WorkSpace\TeleBanking  /* Change using "Use Custom Workspace" */

For deployments of ear's on a remote server - > First install "Deploy Plugin", "Deploy Websphere Plugin", "Weblogic Deployer Plugin". 
                                Then under Configure -> "Deploy war|ear to a Container" 
                                where you can mention the server details like Tomcat.7.x with user/pass and Tomcat URL - https://xyz:8001/manager.html

Plugins:
  Build pipeline, Deploy pipeline, View Job Filters, SCP, SSH plugin, 

Hudson (3.2.2)
-----------------
https://hudsonserver:2014/
Install plugins for SCM using Hudson Plugin Manager (Note: Unlike hudson, Jenkins comes with over 900 plugins and so not required to install them separately).
 Hudson has all same like Jenkins except for few words like "New Job" for "New Item" "Manage Hudson" for "Manage jenkins"


Tomcat (8.0)
-------------
WebServers -> supports only Servlet Container -> Tomcat is one such webserver (only web applications. Java Servlet and JSP). Handles HTTP.
Application Servers -> supports servlet containers, EJB containers -> WebSphere, Weblogic, JBoss are such application servers (web and enterprise apps). 
                       Handles busniess logic. Clients call App Servers like functions.

Server Shutdown Port, HTTP/L.1 Connector port, AJB Connector port

http://harihara:<httpport>/  -> Manager Info ->	 Deploy/Un Deploy

CATALINA_BASE=D:\apache\tomcat
CATALINA_HOME=D:\apache\tomcat
D:\apache\tomcat\conf\server.xml for configuration
                     \context.xml for data sources etc
                     \web.xml
D:\apache\bin/startup.bat and shutdown.bat
D:\apache\tomcat\webapps\ /* has all the web apps deployed and their ear files. You can also copy paste an ear here and bounce tomcat server to deploy */
D:\apache\tomcat\logs\catalina.<date>.log


To create a new server:
 1)copy the $CATALINA_BASE/conf, webapps, temp and work to a new folder D:\apache\tomcat2
 2) In D:\apache\tomcat2\conf/server.xml change the HTTP port numbers
 3) Create a bin dir and write startup.bat and shutdown.bat with below contents.
           set CATALINA_HOME D:\apache\tomcat
           set CATALINA_BASE D:\apache\tomcat2 /* to start tomcat2 server instance */
           D:\apache\tomcat\startup.bat

Maven (3.3.3)
---------------
Maven is also a java build tool like ant.

conf/settings.xml /* Maven configuration details */



steps
*****
-download from maven.apache.org
-set env variables like MAVEN_HOME, CLASSPATH and PATH
-mvn -version
-mkdir D:\HelloWorld
-mvn archetype:generate >> archetype.txt
Note: The archetype.txt has archettypes for different kinds of projects. For example,
        627: remote -> org.apache.maven.archetypes:maven-archetype-webapp (webapp project)
-mvn archetype:generate
 It will ask for the archetype number for the project you want to create. Ex: 627. 
 It will then show the list of plugin versoins for that project type. We can choose latest. It will then download the latest jars for it. 
 It puts it up under $HOME/.mvn repository (which is a local repository).
 It wil then ask for: groupId - com.isrinfo.services, artifactId - Hello, version - 1.0-SNAPSHOT, package - same as group ID
 Finally it creates a dir Hello with pom.xml. You can see the dir structure using "tree /f" command in windows.
    D:\isrinfo\Hello\src\main\java\com\isrinfo\services\App.java
    D:\isrinfo\Hello\src\test\java\com\isrinfo\services\AppTest.java
    D:\isrinfo\Hello\pom.xml  (project object model xml file)

 
 pom.xml - has <groupId>com.isrinfo.services</groupId> 
              <artifactId>Hello</artifactId>
              <version>1.0-SNAPSHOT</version> 
              <package>same as group ID</package>
         - has <dependencies> /* To tell maven to download the junit jar files from repository */
               <dependency> 
                 <groupId>junit</groupId> 
                 <artifactId>junit</artifactId>
                 <version>3.8.1</version> 
                 <scope>compile</scope>
              Note: this xml can be searched in http://mvnrepository.com/ for a given dependency, say, junit or servlet api.
         - has <properties> 
         - has <build><finalName>  /* name of jar file */

-now when you run mvn compile, it creates D:\isrinfo\Hello\target\ dir. It has 
                               D:\isrinfo\Hello\targettarget\classes\com\isrinfo\services\App.java
                               D:\isrinfo\Hello\target\test-classes\com\isrinfo\services\AppTest.class /* this is dependencies. Ex: junit */
                               D:\isrinfo\Hello\target\Hello-1.0-SNAPSHOT.jar
-mvn package will move these artifacts to local repository - $HOME/.m2/repository/com/isrinfo/services/Hello/1.1/Hello-1.1.jar

-We can also run below command to create a particular project type:
 mvn archetype:generate -DarchetypeArtifactId=maven-archetype-webapp -DgroupId=com.isrinfo.services -DartifactId=HelloWeb -Dversion=1.0
 It will automatically connect to maven repository and download any jar files if needed.
 It creates a dir HelloWeb with pom.xml. You can see the dir structure using "tree /f" command in windows.
    D:\isrinfo\HelloWeb\src\main\resources\
    D:\isrinfo\HelloWeb\src\main\webapp\index.jsp
    D:\isrinfo\HelloWeb\src\main\webapp\WEb-INF\web.xml
    /* you may need to create the java folder dir structure though */
    D:\isrinfo\HelloWeb\src\main\java\com\isrinfo\services\App.java
    D:\isrinfo\HelloWeb\src\test\java\com\isrinfo\services\AppTest.java
    D:\isrinfo\HelloWeb\pom.xml  (project object model xml file)
    /* you may also need to update pom.xml to update dependencies. You can  */

Maven Build Life Cycle (goals) - mvn validate, compile, test, package, integration-test, verify, install, deploy
 In case of maven no need to download the "servlet-api-2.5.jar" in to WebConent/WEB-INF/lib

Maven has its own repository "Maven Repository" where the install happens locally. Its Under $HOME/.m2 folder

Allversions builds and jar files are stored under repository at below loction:
$HOME/.m2/repository/com/isrinfo/services/Hello/1.1


archettype /* model to create type of project */

mkdir HelloWorld
mvn archetype:generate >> archetype.txt

groupId - com.isrinfo.services
artifactId - Hello
version - 1.0-SNAPSHOT
package - same as group ID

mvn pom.xml - the pom.xml wil have the values we gave for above (group ID, artifactid, ...)
              it also has <properties>, <	plugins>,  and <dependencies>

It will also have dependecies
<dependency> with groupId, artifactId, version and scope. One can search for dependencies in maven repositor (http://mvnrepository.com/).

target/clases
      /testclasses
Hello-1.0-SNAPSHOT.jar

mvn package /* creates jar file under target folder and also puts it in .mvn local repsoitory */
mvn clean install /* removes target dir and recreates it */
mvn clean package




If we want to create a webapp project, we can run below:
  mvn archetype:generate -DarchetypeArtifactId=maven-archetype-webapp -DgroupId=com.isrinfo.services -DartifactId=HelloWeb -Dversion=1.0
It will automatically connect to maven repository and download any jar files if needed.

The above command will create a project name "HelloWeb" folder in current dir. To view the directory hierarchy 
type "tree /f" command


Maven Java Brains
-----------------
https://www.youtube.com/watch?v=al7bRZzz4oU&list=PL92E89440B7BFD0F6

Used as Build Tool & Project Management Tool

M2_HOME, PATH 

mvn archetype:generate >> archetype.txt

Maven repository has - ArchetType Info & Dependency Info

Archettype - 106 version - 6
  groupId - com.lowes.javaproject /* package */
  artifactId - MavenTestApp /* jar file name */
  Version - initial version 1.0
  Package - jar or war or ear

<groupId>,<artifactId>,<version><scope> are the COORDINATES to find archettype or dependency in the maven repository (repo1.maven.org/maven2/org)


pom.xml - Has archetType info and dependency info. It specifies them using coordinates so that maven can download them from the repository.
          Has <build><plugins> tag to specify any plugins like compiler plugins, jetty plugin. mvn eclipse:eclipse downloads eclipse plugin.
          You can search the coordinates <dependency> tag info in mvnrepository.com

ArchetType numbers are 269 - web j2ee
 
scm:svn:svn+ssh://[username@]server_name[:port]/path_to_repository




---------
CHEF 12.0
----------
http://gettingstartedwithchef.com/first-steps-with-chef.html

curl -L https://www.opscode.com/chef/install.sh | bash
chef-solo -v


/root/chef-repo/# mkdir .chef
echo "cookook_path [ '/root/chef-repo/cookbooks' ]" > .chef/knife.rb

>> knife --version
>> knife cookbook create phpapp
>> knife client list -VV

cookbooks are like libraries (ex: mysql, apache2 tomcat, apt etc) which can be downloaded from "community.opscode.com/cookbooks "
/chef-repo/cookbooks/>> knife cookbook site download apache2
/chef-repo/cookbooks/>> tar zxf apache2-x.x.x..tar.gz

Dir Structure
--------------
/chef-solo  /* For files caching ec: chef-stacktrace.out*/
/chef-repo
   .chef solo.rb web.json cookbooks roles

/chef-repo/.chef/knife.rb /* Has chef server URL, LOG_LEVEL, node_name, cookbook path, client_name, client_key etc */

/chef-repo/cookbooks/phpapp/
   metadata.rb resources, recipes, templates, files, libraries, attributes, definitions 

/chef-repo/cookbooks/phpapp/recipes
   default.rb
/chef-repo/cookbooks/phpapp/attributes
   default.rb

vim metadata.rb /* It has "version" for GIT. Has dependencies whose cookbooks needs to be installed as well using kife */
  add depends "apache2" at the end of the file. 
      depends "mysql"
      depends "php"

vim default.rb /* list of include_recipe that needs to be installed prior for this cookbook. Resources. */
  add include_recipe "apache2"
      include_recipe "mysql::client"
      include_recipe "msql::server"
      include_recipe "php"
      include_recipe "php"
      include_recipe "php::module_mysql"
      include_recipe "apache2::mod_php5"
      
      apache_site "default" do  /* Resources for action */
         enable true
       end
vim solo.rb
    file_cache_path "/root/chef-solo"
    cookbook_path "/root/chef-repo/cookbooks"

vim web.json /* Has run_list and attributes information ex: mysql_root_pasword */
    {
       "mysql": {"server_root_password": "808052769e2c6d909027a2905b224bad", "server_debian_password": "569d1ed2d46870cc020fa87be83af98d", "server_repl_password":                  "476911180ee92a2ee5a471f33340f6f4"},
       "run_list": [ "recipe[apt]", "recipe[phpapp]" ]
    }

chef-solo -c solo.rb -j web.json



#################
# Mysql resources
#################
mysql_service 'default' do
  port '3306'
  initial_root_password 'm3y3sqlr00t'
  action [:create, :start]
end

mysql_database 'wordpress_demo' do
  connection connection_info
  action :create
end


Resource -> represents a peice of system and its desired STATE. Ex: package, service, file, database, cron. It specifies ACTION.
Recipes (policies) -> Resources are gathered in to recipes. Its a configuration file that describes resources and its desired state. 
           Recipes ensure the system is in a desired state.  

run-list (for a node) -> Specifies the SET of recipes (policies) & roles that needs to be executed on that node. 
                         Chef-client downloads the run-list for that node from the chef-server.

coobook -> Is like a "package" of recipes. It contains all recipes, files, templates, libabries required to configure a portion of your infrastructure.
           They map 1:1 peice of software or functionality. Ex: apache cookbook, mysql cookbook.


Search -> search("node", "role:webserver"). Searches nodes with role webserver.


Hosted Chef -> A chef server. Download the tar file from www.getchef.com. Chef client download https://www.chef.com/install 

Chef Infrastructure
-------------------
Chef Server -> Hosted Chef or Chef Server or Chef Server on AWS. (getchef.com).
Chef Client -> It is Administrator workstation where you run knife commands. It is validation_client_name. It installs/creates chef-repo dir.
               /chef-repo/.chef/knife.rb /* Has chef server URL, LOG_LEVEL, node_name, cookbook path, client_name, client_key etc */

Chef Nodes  -> Chef training Lab (learnchef.com). Creates a virtual node in CloudShare Enterprise.
               Node is any physical/virtual machine. Node object is the representation of that physical node within Chef (e.g. in JSON)

Chef Commands
--------------
From chef-client:
$$~/chef-repo>>knife bootsrap <node full dsn name> -X root -P <password> -N  <node short name> -r "recipe[apache]"
          /* Does ssh/scp to node and installs chef-client, configure chef-client, run chef-client, registers chef node on chef-server */
           The node machine will now have /usr/bin/chef-client. ls /etc/chef will have client.pm, client.rb, first-boot.json, validation.pem
           cat client.rb -> has chef-server URL, log_location, validation_client_name, node_name


$$~/chef-repo>>knife cookbook create COOKBOOK_NAME
               knife cookbook site install COOKBOOK_NAME
               knife cookbook site download COOKBOOK_NAME
$$~/chef-repo>>knife cookbook upload apache  /* Upload the cookbook on to the chef-server */
$$~/chef-repo>>knife cookbook show apache  /* list of apache cookbook versions */
$$~/chef-repo>>knife upload cookbooks /* Upload all cookbooks under cookbooks/ dir to chef-server */
$$~/chef-repo>>knife diff cookbooks/apache /* Diff of cookbook on chef-client and chef-server */

$$~/chef-repo>>knife node run_list add module2 "recipe[apache]" /* Adds apache recipe to the node's run_list */
$$~/chef-repo>>knife node run_list remove module2 "recipe[apache]" /* Removes a recipe from the node's run_list */
$$~/chef-repo>>knife node run_list add module2 "role[webserver]" /* Adds a role to the node */
$$~/chef-repo>>knife node list  /* list of all nodes configured in chef-server */           
$$~/chef-repo>>knife node show module2 -l /* shows nodes name, run lists, recipes, roles etc. */
$$~/chef-repo>>knife node show module2 -a hosname /* -a option is to search by attribute */
$$~/chef-repo>>knife role from file webserver.json /* upliad a role to chef-server */
$$~/chef-repo>>knife upload data_bags/vhosts /* upload adta_bags to chef-server */
$$~/chef-repo>>knife environment show _default /* Current environment */
$$~/chef-repo>>knife environment list /* Lists current environment */
$$~/chef-repo>>knife environment from file dev.rb /* Load the enironment to chef-server */
$$~/chef-repo>>knife environment show dev
$$~/chef-repo>>knife search node "platform=centos" /* search nodes with an attribute avalue */
$$~/chef-repo>>knife search node "role=ec2" /* search nodes with role=ec2 */
$$~/chef-repo>>knife ec2 server create -I ami-8d71fe4 -N module5ec2 -x ec2-user -r "role[ec2]" /* ec2 is a plugin whcih allows to work with amazon webservices */
$$~/chef-repo>>knife ssh "role:ec2" "uptime" -x ec2-user -P T8LjasKU /* SSH to the node which has the role of ec2 and run 'uptime' command */
$$~/chef-repo>>knife ssh "role:ec2" "sudo chef-client" -x ec2-user -P T8LjasKU /* SSH to the node which has the role of ec2 and run chef-client */
                          A knife plugin is installed to the ~/.chef/plugins/knife/ directory
$$~/chef-repo>>knife data bag create wpusers
  
foodcritic cookbook_name
.kitchen.yml - specifes driver, platform, provisioner (chef-zero), suite-names wih run_lists to be tested for a cookbook.
chef-shell - chef-shell.rb has contents same like knife.rb for chef-client/server and license key to connect and debug a recipe.
bash resource  - cmd << EOF



Dir Structure
--------------
/chef-solo  /* For files caching ec: chef-stacktrace.out*/
/chef-repo
   .chef solo.rb web.json cookbooks roles data_bags environments

/chef-repo/.chef/knife.rb /* Has chef server URL, LOG_LEVEL, node_name, cookbook path, client_name, client_key etc */

/chef-repo/cookbooks/phpapp/
   metadata.rb resources, recipes, templates, files, libraries, attributes, definitions 

/chef-repo/cookbooks/phpapp/recipes
   default.rb
/chef-repo/cookbooks/phpapp/attributes
   default.rb


Resource examples
--------------------
package "haproxy"  do
  action :install
end

service "httpd" do
  action [:enable, :start]
end

template "/var/www/html/index.html" do
  source "index.html.erb"
  mode "0644"
end


Run-list example for a node
----------------------------
run_list: recipe[apache]
          recipe[mysql]
          role[webserver]

Now login in to the node and run "chef-client". The Chef-client downloads the run-list for that node from the chef-server and ensures the node is the same state as mentioned in the recipes. If it is not in that STATE it will bring to that state by performing the ACTION specified in the recipe. Thus, the chef-client works in test/repair mode.


Node Objects
-------------
Represented as JSON. Stored in chef-server. It has properties: "attributes, run_list, chef_environment".
OHAI takes an inventory of the system and and emits JSON data. Ex: ohai hostname, ohai memory.
Node object has attribues which are hashes.
In ~/chef-repo/cookbooks/apache/attributes/default.rb you add below line to set an attribute name and value
    default['apache']['greeting'] = "World!" 
then in In ~/chef-repo/cookbooks/apache/templates/default/index.html.erb  update to use <%= node['apache']['greeting'] %>

$$~/chef-repo>>knife cookbook upload apache 
Login to the node and run chef-client
  
Role
----
Role allows to encapsulate run lists and attributes required for a server (identical nodes).
roles are defined as .json files under say ~/chef-repo/roles/webserver.json. They basically create/override attributes values.

Role must have a name. May have - description, set run_list, sets node attributes (default/override).
Roles help override the default values of the attribues set in the cookbook recipes.

Attribues are set by ohio. cookie, role, environment.

chef-client.json
{
 "name" : "chef-client",
 "description : "Manages the chef-client",
 "run_list" : [
       "recipe[chef_client]",
       "recipe-chef-client::delete_validation]"
              ]
}

Data_Bags
----------
~/chef-repo/data_bags  -> defines attributes in data bags.
Used for encrypting data. Organizing data.

Encrypt:
openssl rand -base64 512 ltr -d '\r\n' > mysql_secret_key
knife data bag create passwords mysql --secret-file ~/chef-repo/.chef/mysql_secret_key

Environment
------------
mkdir /chef-repo/environments
Environments have name, description, cookbooks
vim dev.rb production.rb
  name = "dev
  description "For dev"
  cookbook "apache", "=0.2.0"

Using chef-server UI you can change the environment for a node.


Communities
-------------
https://supermarket.getchef.com for a list of chef cookbooks

/chef-repo/cookbooks/>> knife cookbook site download apache2 /* cookbook site plugin to search show download  etc... */
/chef-repo/cookbooks/>> tar xzvf apache2-x.x.x..tar.gz

learnchef.com
docs.opscode.com


Puppet 3.3 (latest is 4.1) PE:3.1 port:8140
--------------------------------------------
https://www.youtube.com/watch?v=Drl35Bpc6OE
Puppet Ecoshphere - Agent/Master Infrastructure
                    Puppet DB
                    Puppet Enterprise orchestration engine (MCollective) port: 61613
                    Puppet Forge (About 3000 modules)

Puppet Agents are software packages installed on each server node. Does the work of installing and configuring software. Gets MANIFESTS from master and executes them.
Puppet Master/Puppet Server is a server process that serves Puppet Agents. Coded in Ruby and runs on JVM. Listens on port 8140.
MCollective is the "push" capability of the Puppet ecosphere. Uses SSL and MQ. 


**MODULE is a collection of manifest files *.pp 
node[environment][production] => /etc/puppetlabs/puppet/environments/production/modules/ /* $modulepath directory has manifests, file, lib, template, test folders */
 $modulepath = ./modules:$basemodulepath:othe custom directories.
 $basemodulepath = has global module directories


Installing Puppet on Linux machine
------------------------------------
https://docs.puppetlabs.com/puppet/latest/reference/install_pre.html

1) Enable puppet repository 
    sudo rpm -ivh https://yum.puppetlabs.com/puppetlabs-release-el-7.noarch.rpm
        *RPM tutorial - http://www.tecmint.com/20-practical-examples-of-rpm-commands-in-linux/
2) Install puppetserver which also instals puppet agent
    sudo yum install puppetserver

3) /etc/sysconfig/puppetserver - JVM memory - JAVA_ARGS="-Xms512m -Xmx512m"
4) /etc/hosts - add puppet to localhost.                  



$$>>yum install puppet-server /* Install on a master */
$$>>yum install puppet /* Install on an agent */
$$>>puppet master /* runs master with id puppet on port 8140 */
$$>>puppet agent --test --debug /* runs agent with id root on a node */
$$>>puppet cert list /* lists client certificates */
$$>>puppet config print all

/etc/puppet/puppet.conf on the agent which will have server=<puppet server name>
/etc/puppet/manifests/site.pp /* manifest file on server will have: */
   class toolbox {
       file { '/usr/local/sbin/puppetssimple.sh':
              owner => root, group => root, mode => 0755
            }
   }
   node 'puppetagent.example.org' {
         include toolbox 
   }
      
After writing above file you need to run 
puppet agent <options> /* runs an agent on a node */

it will create the /usr/local/sbin/puppetssimple.sh file with 0755 perms on agent node.

similarly 
/etc/puppet/manifests/class/apache.pp on server will have 
   class toolbox {
       file { '/usr/local/sbin/puppetssimple.sh':
              owner => root, group => root, mode => 0755
            }
   }
   node 'puppetagent.example.org' {
         include toolbox 
   }


The RESOURCES can be a file (shown in above example), package, service, exec, user. Example:

package { 'openssh':
     ensure => present,
     }
The resources are referenced as Package['openssh'], File['/etc/puppet/xyz/pp']
$$>>puppet resource service httpd ensure=running enable=true

classes are containers of different resources. It can also define parameters.


node 'web01' {  /* Nodes are defined in manifests files *.pp */
   include apache
   }


catalog is the complete list of resources, and their relationships, that the Puppet Master generates for the node.
    saved at /var/lib/puppet/client_date/catalogs/$certname.json

Puppet fundamentals
--------------------------
automatic configuration management tool
Master - catalog/configuration manifest file (*.pp) for each node.
Agent - enforces configuration (the *.pp file)

www.puppetlabs.com

Differences:
   Unlike Puppet, CHEF does not enable pushing policy, instead it needs to be configured to query the master periodically. 
   Puppet Master has to be a Linux m/c. CHEF support multiple platforms and OSs.
   CHEF server needs to be running on 64 bit OS.

Used to maintain consistent web server architecture across three US data centers.
puppet modules reside on master. Modules are managed by GIT.

facter - a program that puppet uses to gather host information. Node Agent tells the master its properties of the host as "key" => "value" pairs. 
puppet master should installed ONLY on Linux machine
puppet enterprise console

puppet META parameters are 'before', 'require', 'notify', 'subscribe' to control the order of resource execution in .pp files.

         (Facts - node name, certificates, environment)
MASTER <------------------------------------------------------ AGENT

         (Master Compiles a CATALOG and sends it to Agent)
MASTER ------------------------------------------------------> AGENT
       CATALOg = Agent FACTS + External DATA(Env, PuppetDB) + Puppet Manifests/templates (main manifests, puppet forge modules, modules)

Dir Structure
--------------
/etc/puppetlabs/puppet/environment/production/
    environment.conf manifests modules 
/etc/puppetlabs/puppet/environment/production/environment.conf /* configures $modulepath, $environment_timeout */

/etc/puppetlabs/puppet/environments/production/modules/<modulename>
    manifests <dependent module name> file lib template test spec facts.d 


Configuration files
------------------------
$confdir = /etc/puppetlabs/puppet/
$varlib =  /var/lib/puppet/ssl/certs

**/etc/puppetlabs/puppet/puppet.conf 
     This file will be there in master and agent servers
     [main]   /* contains dns_alt_names, logdir, rundir, ssldir, runinterval */
     [master] /* environmentpath, basemodulepath */
     [agent]  /* classfile, localconfig, server=puppetmaster */
     server = puppetmaster
**/etc/puppetlabs/puppet/environment/production/environment.conf /* configures $modulepath, $environment_timeout */

**/etc/puppet/manifests/site.pp /* main manifest file on server will have: */

Firewall - Add record in /etc/sysconfig/iptables to open tcp/8140 port  
         - sudo service iptables restart

Puppet Master Installation -  Puppet Master, Apache, Phusion Passenger, Configure Puppetmaster, Launch
              Certification - sudo puppet master --verbose --no-daemonize --onetime
          $$>>puppet cert list /* lists client certificates */
              puppet cert sign <name> /* sign one of the pending requests */

Puppet Agent Installation - Puppet repository, puppet 
              Certification - sudo puppet agent --verbose --no-daemonize --onetime  /* Generates certificates and sents request to Master */
              

**MODULE is a collection of manifest files *.pp 
node[environment][production] => /etc/puppetlabs/puppet/environments/production/modules/ /* $modulepath directory has manifests, file, lib, template, test folders */
 $modulepath = ./modules:$basemodulepath:othe custom directories.
 $basemodulepath = has global module directories


Puppet commands
---------------
$$>>sudo ./puppet-enterprise-installer -s master.answer  /* Installs master, DB, cloudprovisioner, PE console (port 443) */
$$>>sudo ./puppet-enterprise-installer -a master.answer  /* Installs with answers in master.answer file */

$$>>yum install puppet-server /* Install on a master */
$$>>yum install puppet /* Install on an agent */
$$>>puppet cert list /* lists client certificates */
    puppet cert sign <name> /* sign one of the pending requests */
$$>>puppet config print all

puppet master --verbose --no-daemonize --onetime /* Run Master */
puppet agent  --verbose --no-daemonize --onetime /* Run Agent */

puppet module list -- tree /* view available puppet modules in puppet forge */
puppet module search <name> -search forge /* search a puppet modules in puppet forge https://forge.puppetlabs.com */
puppet module install puppet-labsapache --modulepath /etc/puppet/environment/production/modules/

puppet facter /* generates list of host information as key/value pairs */
facter <key> ex: facter ipaddress

examples of resources - exec, user, package, service, notify, resources, schedule, ec2_instance
puppet resource <resource type> /* gives the current state of all resources */
puppet resource user root > root.pp /* manifest */
puppet describe --list /* list resource types */
puppet describe <res_type> /* describe resource type */
puppet apply root.pp --noop /* updates manifest */


puppet resource service puppetmaster
puppet resource service puppetagent
service --status -all
service apache status


HIERA
-----
Provides separate place for storing node-specific data. Not tied to any manifest or module. Helps minimize repetition.
Data stored in YAML to define key/value pairs. .yaml files are DATA SOURCES. We can have one for each node agent.

Complete example: https://docs.puppetlabs.com/hiera/latest/complete_example.html
                  https://docs.puppetlabs.com/hiera/latest/data_sources.html#json

**More Hiera - http://puppetlunch.com/puppet/hiera.html 
**hiera-eyaml - 
**puppet-mysql - http://rnelson0.com/2015/02/02/deploying-mysql-with-puppet-without-disabling-selinux/

/etc/puppet/hiera.yaml 
     :backends:
        - yaml
        - json
     :yaml:
        :datadir: "/etc/puppetlabs/code/environments/%{environment}/hieradata"
     :json:
        :datadir: "/etc/puppetlabs/code/environments/%{environment}/hieradata"
     :hierarchy:
        - "nodes/%{clientcert}"
        - "virtual/%{::virtual}"
        - "osfamily/%{::osfamily}"
        - common

/var/lib/hiera/wiki.yaml
    ---
    classes:
      - mediawiki
      - linux
    mediawiki::wikisitename: wiki
    mediawiki::wikimetanamespace: Wiki
    mediawiki::wikiserver: http://172.31.0.202
    mediawiki::wikidbname: wiki

/var/lib/hiera/wikidefault.yaml  - will have default values settings ex: mediawiki::wikidbname
    ---
    mediawiki::wikidbname: wikidb
    mediawiki::wikidbuser: root
    mediawiki::wikidbpassword: training

puppet apply --debug --verbose --report --show_diff --pluginsync --summarize --detailed-exitcodes \
             --hiera_config /opsclick/opsclickdeployers/data/hiera_file.yaml 
             manifests/site.pp

puppet apply --debug --verbose --report --show_diff --pluginsync --summarize --detailed-exitcodes  \
             --hiera_config  ./myhiera.yaml ./manifests/site.pp

Opsclick AWS AccessKey - AKIAJAPMOD4BAC3UQB5Q

common.yaml
-------------
---
classes: mysql::server
mysql::server::root_password: 'passwordy'


common.json
------------
{
  "classes": "mysql::server",
  "mysql::server::root_password": "passwordj"
}



EXAMPLE
----------
/etc/puppetlabs/puppet/environment/production/
    environment.conf manifests modules 
/etc/puppetlabs/puppet/environment/production/environment.conf /* configures $modulepath, $environment_timeout */

/etc/puppetlabs/puppet/environments/production/modules/<modulename>
    manifests <dependent module name> file lib template test spec facts.d 


/etc/puppetlabs/puppet/environments/production/manifests/node.pp

node 'wiki' {

  hiera_include('classes')
  $wikisitename = hiera('mediawiki::wikisitename')

  $wikisitename = 'wiki'
  $wikimetanamespace = 'Wiki'
  $wikiserver = 'https://172.23.21.141" 
  $wikidbserver = 'localhost'
  $wikidbname = 'wiki'
  $wikidbuser = 'wiki'
  $wikidbpassword = 'root'
  $wikiupgradekep = 'puppet'

  class {'linux':}
  class {'mediawiki':}
}

node 'wikitest' {

  $wikisitename = 'wikitest'
  $wikimetanamespace = 'Wikitest'
  $wikiserver = 'https://172.23.21.142" 
  $wikidbserver = 'localhost'
  $wikidbname = 'wiki'
  $wikidbuser = 'wiki'
  $wikidbpassword = 'root'
  $wikiupgradekep = 'puppet'


  class {'linux':}
  class {'mediawiki':}
}

class linux {

  $admintools = ['git', 'nano', 'screen']

  package { $admintools:
    ensure => 'installed',
}


/etc/puppetlabs/puppet/environments/production/modules/mediawiki/manifests/init.pp

class mediawiki 
{

  $phpmysql => $osfamily? {
     'redhat' => 'php-mysql',
     'debian' => 'php5-mysql',
     'default' => 'php-mysql',
  }
   

  package { $phpmysql:
    ensure => present,
  }


  if $osfamily == 'redhat' {
     package { 'php-xml':
       ensure => present,
     }
  }


  class { '::apache':
    docroot    => '/var/www/html',
    mpm_module => 'prefork',
    subscribe  => 'Package[$phpmysql]',  /*  'before', 'require', 'notify', 'subscribe' to control the order of resource execution in .pp files */
  }


  class {'::apache::mod::php':}
  
  vcsrepo { '/var/www/html':
    ensure   => 'present',
    provider => 'git',
    source   => "https://github.com/wikipedia/mediawiki.git",
    revision => 'REL_25',
  }

  file { '/var/www/html/index.html':
    ensure   => 'absent',    
  }

  File['/var/www/html/index.html'] -> Vcsrepo['/var/www/html']

  class { '::mysql::server':
    root_password => 'training',
  }

  class {'::firewall':}

  firewall { '000 allow http access':
    port   => '80',
    proto  => 'tcp',
    action => 'present',
  }

  file { 'LocalSettings.php':
    path    => '/var/www/html/LocalSettings.php',
    ensure  => 'file',
    content => template('mediawiki/LocalSettings.erb'),
  }

} /* End of class mediawiki */

 




PuppetConsole
---------------
https://console.domain.com:443 

sftp -o StrictHostKeyChecking=no -i .ssh/ec2-user.pem ec2-user@ec2-176-34-71-204.eu-west-1.compute.amazonaws.com


$codedir/puppet.conf
/etc/puppetlabs/puppet/puppet.conf /* Puppet’s main config file. Has main, master, agent, user sections.*/

Configuration Management -> Overview, Events, Reports
                                      Events -> check for Nodes, Classes, Resources.

Nodes -> Inventory
Nodes -> Classification -> PE Console group -> Classes -> puppet_enterprise::profile::console class. Set the parameter/values 
Nodes -> Classification -> PE Master  group -> Classes -> puppet_enterprise::profile::master::puppetdb.
Nodes -> Classification -> Rules -> Fact
Nodes -> Classification -> Edit node group metadata -> Fact -> ENVIRONMENT


Create node groups (are hierarchical) - Production Env Groups, Agent-Specified Environments
Create rules to dynamically add and remove nodes from node groups
Assign classes to node groups


PuppetEnterptise(3.4)
---------------------
sudo puppet-enterprise-installer   /* Monolithic Installation only. NOT Split installation */
Install using https://<install platform hostname>:3000

sudo ./puppet-enterprise-installer -s master.answer  /* Installs console, master, DB, cloudprovisioner */
sudo ./puppet-enterprise-installer -a master.answer  /* Installs with answers in master.answer file */

/etc/puppetlabs/license.key
/opt/puppetlabs/bin

/etc/puppetlabs/puppet/environments

PuppetDB
------------
/etc/puppetlabs/puppetdb/conf.d  /* configuration file [database] section */
HSQLDB, PostGresSQL
puppet install module puppetlabs-puppetdb module

/opt/puppetlabs/server/data/postgresql/9.4/data/postgresql.conf  /* configurations */
sudo /etc/init.d/pe-postgresql restart /* restart Puppet DB*/


Cloud Provisioning
----------------------
puppet node_aws list --region  /* list EC2 instances */
puppet node_aws create / bootstrap
puppet node_aws terminate

puppet node_aws create --image ami-edae6384 --keyname <key_name> --type m1.small --region us-west-2 --group <security group>
/* to  install say puppet enterprise on to a node */
puppet node install --login ec2_user --keyfile <key_file.perm> 
                    --install-script puppet-enterprise 
                    --installer-paload <path to the tar.gz file> 
                    --install-answers <answers_file>  <ec2_public_ip_addr> 



puppet node_aws list_keynames /* list key/pair names */
puppet node_aws bootstrap --region us-east-1 --image ami-0530e66c --login root --keyfile ~/.ec2/ccaum_rsa.pem --keyname ccaum_rsa --type t1.micro

puppet node_aws terminate <public ip address> 
ssh -i ~/.ssh/mykey.pem root@<public ip address>



/etc/puppetlabs/puppet/puppet.conf(agent)
------------------------------
[main]
certname = agent01.example.com
server = master puppet url
environment = production
runinterval = 1h

/etc/puppetlabs/puppet/puppet.conf(master)
-------------------------------
[main]
certname = agent01.example.com
server = agent puppet url
environment = production
runinterval = 1h
static_variables = true
trusted



Amazon Web Services (S3, EC2)
------------------------------
Course by Elias Khnaser @ekhnaser
AWS is Born in 2002. Started with S3and then EC2.
SOA Architecture - Service Models - IaaS, PaaS, SaaS
                   Deployment Models - Public, Private, Hybrid, Community

Google App Engiine, Microsoft Azure are also like AWS

Security Groups, Virtual Private Cloud, Direct Connect, Import/Export, VPN Access, Dedicated Server
IAM - User/Service Management, Control Access to AWS resources, Multifactor Authentication, API keys 
      Users, groups, roles, manage user permissions/policies,

Amazon Management Console, Amazon Machine Image (AMI), 
FREE Tier

     
EC2 (Virtual Servers) - Scalable Platform for VM's
                      - 10 Regions, GovCloud, and Availability Zones (which will have data centers), 
                        AWS Edge locations have ex: DNS (you can consume resources but not put one).
          - Choose AMI -> Choose Instance Type -> Configure Instance -> Add Storage -> Tag Instance -> Configure Security Settings -> Review.
          - AMI refers to a virtual disk template (ex: OVA, OVF). Import/Export your own AMI's.
          - Instance types - MicroInstance, General Purpose, Compute Optimized, GPU, Memory optimized, Storegae optimized
          - EC2 Pricing - On-Demand instance, Reserved Instances, Spot Instances (unused AWS capacity, bid), Misc. Pricing (cdn.awsnow.info)
          - EC2 Instance Types - General (t2.small/m3/m4.4xlarge), Compute Optimized(C4/C3), Memory Optimized (R3), GPU (g2), Storege (i2/d2)

AWS Storage types - Ephemeral, S3 (Simple Storage Service), EBS, EFS(NAS).

EBS - Elastic Block Storage (Volumes + Snapshots + EFS (NFS4))
    - Not Internet Accessible, Persistent filesystem for EC2, Does not need to be attached to an instance
    - Volume types - GP2, Magnetic, io1 (Provisioned IOPS), RAID, EBS-Optimized Instances
    - Snapshots are stored in private area on S3 which are not accessible. You can see then only under EC2 instances. They are incremental. Used to resize volumes.

VPC Virtual Networking on AWS
         - Virtual Private Cloud - IGW, VPG, CG
         - VPC's fall in a Region. Subnets fall in Zones.
         - VPC is a logically isolated network in AWS cloud. Its by regions. VPC wizard. CIDER /16 - /24
         - Subnet could be public or private. Public subnets go through firewall "NAT" to get in to Private Subnet. They are by AZ's.
         - VPC address is Class B /16 (ex: 192.168.0.0/16) and Subnet Addresses are Class C /28 (ex: 192.168.1.0/24)
         - Route Tables have 192.168.0.0/16 mapped to local
         - Security Groups is resource level traffic firewall, Ingree/Egress, Stateful
         - ACL is source/protoocl filtering, Subnet level, Stateless
         - IGW's are created by default ex: 192.168.0.0/16. They are gateways to connect to Internet world.
         - Elastic IP addresses (pulic IP) are associated to the Instances.
         - Networking -> VPC -> VPC Peering connections

Security Groups
         - Inbound/Outbound rules 
         - A resource can have more then one SG.
         - Instances with in the same security group can communicate.

Access COntrol List
         - Inbound/Outbound rules 
         - One NACL per subnet only.
         - Lower numbered ones are processed first.

VPC Access - Connecting to AWS VPC's from outside of AWS infrastructure: 
               1) VPN(Hardware Based, Direct Connect)
               2) Gateways (Internet Gateway, Virtual Private Gateway, Customer gateway)
           - VPN Direct Connect is a Private VPN connection FROM DataCenter through a "CoLocation" site TO AWS Cloud.
           - VPN connection to connect "Customer Gateway" to "Virtual Private Gateway" on AWS side. You can download the VPN configuration.

S3  - NOT a file system. Its like a DB to store objects. 
    - One per Region atleast.
    - Supports REST/SOAP API's
    - Types - Standard and Reduced Redundency Service (RRS)
    - Versioning
    - Security - IAM, Bucket Policies, ACL's
    - Properties Tab has: 
        - Permissions
        - Static Web Hosting - 
        - Logging/Events, Versioning, 
        - Lifecycle of data/bucket, Rules, Trigger event actions using Lambda
        - Cross-Region Replication
        - Tags/Requester Pays
    - Website Hosting 
    - s3fs to mount ex: s3fs static.example.com /mnt/static.example.com


Glacier - Very cheap storage, Ideal for archiving & backup, Accessed by REST ful API's
        - Create Vault, Set access to Vault for the users/groups using IAM
        - ARN (Amazon Resource Name)
        
Elastic Load Balancer (ELB) is like a Load Balancer
     - Region wise Load Balancer. Balance servers across AZ's.
     - At platform level and NOT at instance level
     - Integrates with Auto-Scaling
     - SSL, Health Checks, CloudWatch, Route 53
     - Service component under EC2 (LoadBalancing)
     - Configure: Under EC2->LoadBalancing -> Create LoadBalancer, Specify VPC name in the region, Listener Configuration (HTTPS/443 -> HTTP/80)
                  Add subnets, Security Groups, New SSL certificate & Protocol for pings for HealthChecks, 
                  Add EC2 instances, Tags


Auto Scaling - Expand or Shrink your EC2 instances on-demand based on load. Uses Cloud Watch..
             - Elasticity, Bootstraping (Updating AMI)/Dynamic Configuration, CloudWatch or Manual Scheduling, Notifications (SQS, SNS), 
             - Components: Launch Configuration template, AutoScaling Groups, Scaling plans
             - Configure: Under EC2->AutoScaling->LaunchConfiguration->CreateAutoScalingGroup->
                          *CreateLaunchConfiguration->
                              ->Choose AMI, Instance, Configure details(here you can put bootstrap scripts), Add Storage, Security Grp. 
                          **AutoScalingGroup
                              -> Choose the number of instances in the group, VPC network, Subnets, Scaling Policies (When & What to do).

Route 53 - DNS defualt port UDP port 53
         - They are at Edge locations. World wide Distributed DNS
         - Database of name to IP mappings
         - 100% SLA uptime
         - *Server health checks
         - *Routing Policies: Single, Weighted, Latency, FailOver, Geolocation
         - *Hosted Zones, *Create Record sets


IAM  - User and Service management, Control Access to Resources, Multi-factor Authentication, API access
     - Policies are a set of permissions.


Amazon Databases - RDS (MySQL, Oracle, SQL, Postgres SQL, Aurora)
                 - Non-RDS (SimpleDB, DynamoDB, MongoDB, CouchBase)
                 - RDS instances have Master, StandyVy (Slave), Read Replica and Multi-AZ Deployment for backup's.

BackUp - EBS backup is through snapshots/volumes or creating images from snapshots.
       - S3 backup is through Versioning and Glaciers.
       - RDS backup is through setting Automatic backup / maintenance options for that RDS.

Amazon Simple Services - SES (), SNS, SQS

Amazon Lambda - Event-Driven compute service. Runs a code on occurance of an event.

Amazon API - application to application communication method
           - All AWS services are API capable

CloudWatch - Basic cloud monitoring, Detailed monitoring, alarms/alerts, API's

CloudFront - AWS Content Delivery Network.
           - CloudFront DISTRIBUTION sent to all CloudFront Edge locations.

CloudFormation, CloudWatch, ElasticBeanStalk, CloudTrail(logging)
                     
-----------


http://docs.aws.amazon.com/gettingstarted/latest/awsgsg-intro/gsg-aws-tutorials.html

console.aws.amazon.conm/ /* AWS management console */
   click on EC2 (Virtual servers in the cloud)
   click on Create Instance -> This shows many different OS. Choose on AMI (Amazon Machine Instance). Ex: Linux AMI. 
   In further steps it allows you to choose instance types, configure network details, add storage, Tag instance, Configure Security group 
   In the EC2 dashboard. Search for your instance. Note the Public DNS. Thats the machine name you will use to connect using the putty.

Steps to create key pairs:  
   http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair
   Amazon EC2 uses publick-key cryptography to encrypt and decrypt login information. Amazon stores only public key and you have private key.
   The public and private keys are known as key pairs. Each key pair requires a name. Amazon EC2 associates the public key with name that you specify as key name.
   1) Go to https://console.aws.amazon.com/ec2/    
   2) Choose a region. In the navigation pane, under NETWORK & SECURITY, choose Key Pairs. Choose Create Key Pair.
   3) Enter NAME of the new key pair in the Key pair name and then click Create.
   4) The PRIVATE KEY file is automatically downloaded by your browser as .pem file.
   
Security Groups:
   A security group acts as a virtual firewall that controls the traffic for one or more instances. 
   It allows you to configure which traffic, ports and IP addresses can flow down to the instance.
  
IAM allows you to create users/groups/services under your AWS account.   

   create key pair, create security group, (20(SSH), 80(HTTP), 8140)  EC2 
   
Putty Key Generator - Import the .pem key file and then click 'save private key' to save as .ppk file.
                      Connect to the xyz-compute1.amazonaws.com with the .ppk key under SSH->Auth.



DOCKER
-------
image is a file like ex: ubuntu:latest. An Image will have a union file system. It can have "Volumes" and exposed "Ports".
CONTAINER is like a VM with its own kernel space:
          kernel namespaces (pid/net/mount/filesystem namespaces)
          cgroups (how much of system resources can be allocated) 
          Capabilities (few capabilities/access as root but not all)

*DOCKER by Nigel Poulton
-------------------------
DOCKER Engine is an implementation of container concept (like CentOS, Ubuntu is for Linux kernel)
/run/docker.sock
docker -H <ipaddress>:2375 -H unix:///var/run/docker.sock -d &  /* Running docker as daemon on current machine at port 2375 and also on docker.sock locally */
  On client do export DOCKET_HOST="tcp://<ipaddress>:2375"
  /var/lib/docker/aufs/diff/<image_layer_id>/.... /* Image file system directory structure */
    /var/lib/docker/aufs/layers/
  docker start <container_id>
  docker attach <container_id>
  dcocker commit <container_id> <new_simage_name> /* save the container as an image */
  docker save -o /tmp/myimage.tar myimage /* save an image file in to a tar */
  docker load -i /tmp/myimage.tar  /* extract the tar file in to an image */
  docker images

  docker stop <container id> /* sends STOP signal to PID 1 running on the container
                                the /bin/bash that is ran initially gets PID1 */

  /var/lib/docker/containers/   has the list of containers currently on the host
  docker rm <container id> /* can not remove a running container. stop and then rm. or use rm -f for force kill.
                              once rm is successful the file under /var/lib/docker/containers/ will be removed too */
  docker top <container id> 

  docker inspect /* can show containers pid - docker insect | grep pid */
  nsenter -mnpuit <pid> /bin/bash 
  docker-enter <container id>
  docker -exec -it <container id> /bin/bash  /* recommended way to get a terminal inside container */
  docker run -v /usr/local/bin:/target jetazzo/nsenter /* installs nsenter and puts the exe under /usr/local/bin */
  
 Dockerfile - Contains instructions to build an image  
  docker build -t helloworld:0.1 <path of the dir where Dockerfile is located> /* -t is to tag the image  */
  docker images --tree 
  docker history <image id>
  docker run hellowworld:0.1
  docker tag <image id> <repositoryname>:<tag> ex: npoulton/helloworld:1.0
  docker push npoulton/helloworld:1.0 
  docker rm <container id> /* deletes containers first */
  docker rmi <image id> /* deletes image */
  docker logs -f <container name>  /* acts like tail command */
  docker pull npoulton/hellowworld:1.0
  Note: Each instruction in docker file adds a new layer to the image being built.
  RUN  - Built time instruction, Adds layers to image, Used to install apps
  CMD  - Runtime instruction. Run commands in containers at launch time. Similar to docker run <args> /bin/bash
         Shell form - All commands are prepended by /bin/sh -c ex: echo $var1
         *Exec form - JSON array style ["command", "arg1"]. No need of shell.
  ENTRYPOINT - Similar to CMD command. ex: ENTRYPOINT echo. 
               When you run docker run <args> Hello there - The Hello there is passed as an argument to the echo command.
               These arguments are passed to CMD too in EXEC form.
  ENV - var=value. 
  VOLUME /data

   docker run --rm \    /* builds a maven project without installing maven in the host */
              -v $(pwd):/project \
              -w /project \
              --entrypoint mvn \
              maven:3.3.3-jdk-8 clean install

 Docker Volume
   docker volume create, ls, rm commands
   docker run -it -v /test-vol --name=voltainer ubuntu:15.04 /bin/bash 
                /* creates test-vol directory under / of container */
   docker inspect voltainer - shows the dir being stored under /var/lib/docker/volumes/<hugestring mapping test-vol dir>/
   docker run -it --volumes-from=voltainer ubuntu:15.04 /bin/bash
   docker run -v /data:/data  /* mounts data dir form host to mount point inside of a container */
   docker rm -v <container> /* deletes the volume in a container. Deleting just a container does not delete the volume */
   docker stop voltainer; docker rm -v voltainer
   Docker Volume Containers 
          docker create -v /dbdata --name dbdata training/postgres /bin/true
          docker run -d --volumes-from dbdata --name db1 training/postgres 
   /* Removing dangling volumes */
   docker volume ls -f dangling=true
   docker volume rm $(docker volume ls -qf dangling=true)

    
 Docker Networking
   docker0 - network interface like eth0 which acts like a switch (software). Its like bridge. 
   yum install bridge-utils
   brctl show docker0 
   every container automatically gets an interface attached to the docker0 bridge
   /var/lib/docker/containers/<containerId>/hosts & resolv.conf (copy of host)  
   docker run -d -p <host ipaddress>:5003:80/tcp --name=web1 apache-img

   Links - For communication b/w containers only.
    docker run --name=rcvr --link=src:alias-src it ubuntu:15.04 /bin/bash

  Docker Logging
    docker -d -l debug &
    /etc/default/docker - add DOCKER_OPTS="--log-level=fatal --bip=150.150.0.1/24 --icc=true--iptables=false"
    docker logs <containername>
    ip link del docker0
    iptables -L -v


 Registries
   Registries have repositories
   docker run -d -p 5000:5000 --name registry_container registry:2 /* running the registrycontainer */ 
   docker tag <image id> debian8.docker.course:5000/priv-test   /* debian8.docker.course is DNS name of the host where registry container is running using the above command. priv-test is the repository name */
   Note: /etc/default/docker  DOCKER_OPTS="--insecure-registry debian8.docker.course:5000"
   docker run -d debian8.docker.course:5000/priv-test

 **Docker Hands-On

    docker pull tomcat:8-jre8
    docker build -t dockertest-app:0.1 .  
    docker run -it --rm -p 80:8080 tomcat:8-jre8
    docker run -d -p 80:8080 --name apachetest dockertest-app:0.1
    docker logs <container id> /* To view logs of even a dead container */

    docker exec -it <containerId> bash
    docker run --rm -v /var/run/docker.sock:/var/run/docker.sock nate/dockviz images -t  /* images tree */
    
    Github:WebHooks/Service -> Docker Automated Build:Webhooks -> tutum(node->services->Triggers)
   
docker-compose.yaml
-------------------------
db: 
   image: mysql:5.6
   environment:
      - MYSQL_ALLOW_EMPTY_PASSWORD=no
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_USER=testuser
      - MYSQL_PASSWORD=testuser
      - MYSQL_DATABASE=groceryappdb
   volumes:
      - ./init:/docker-entrypoint-initdb.d
   expose:
      - "3306"
app:
   image: pvdevops/dockertestapp
   links:
     - db:mysql
   ports:
     - "80:8080"

   The pvdevops/dockertestapp image can be ran on a container with the host port 8090 mapped to the container exposed port    of 8080. Check if it is successfully deployed on the host 52.0.228.60 using below URL's: 
   http://52.0.228.60:8090/sample   /* for the sample.war file *.
   http://52.0.228.60:8090/webapptest   /* for the webapptest.war file *.

Docker Components - Docker Engines, Images, Containers, Registries & Repositories
Docket registry - hub.docker.com

docker-machine 
    windows - driver=OracleVirtualBox, OS=boottodocker.iso
    cloud providers/AWS - driver=amazonec2, OS=Ubuntu 12.04+
    ex: docker-machine create -d virtualbox mynode1
        docker-machine create --driver amazonec2 --amazonec2-access-key AKI******* 
                    --amazonec2-secret-key 8T93C********* --amazonec2-vpc-id vpc-****** aws01





docket pull /search/ ubuntu:latest /* Download an image from docker public registry */
docker run  ubuntu:14.04 /bin/echo 'Hello world'
docker run -it ubuntu:14.04 /bin/bash /* interactive terminal */
docker run -d ubuntu:14.04 /bin/bash  /* run as daemon */
docker run --rm -it ubuntu /bin/bash /* Creates container from image */
docker run --rm -it name=<container_name> /bin/bash /* Runs a command in the container */
docker run ubuntu -d ping 8.8.8.8 /* Runs 'ping' in container on background. ENTRYPOINT */
docker run -d -P -p 80:5000 training/webapp python app.py /* P for using host ports */
docker run -d --name db training/postgres /* Naming a container */
docker run -d -P --name web --link db:db training/webapp python app.py
docker run -d -P --name web -v /webapp training/webapp python app.py

docker images /* list images */

docker ps -l /* list of containers container_names running */
docker logs <container_name>
docker exec -it <container_name> /bin/bash /* Run bash command in the container and put us in tty mode */
docker exec -it <container_name> ps aux
docker top <container_name> /* view procs running in the container */
docker stop <container_name>
docker stop <container_name>
docker ports <container_name>
docker rm <container_name>  /* removes the container from the host */
docker rmi training/sinatra /* removes the image form te hhost */
docket inspect <container_name>
docker commit -m "Added json gem" -a "Kate Smith" <container_ID> ouruser/sinatra:v2

docker tag <Image_ID> <user>/<image_name>:<tahvalue> /* TAG and Image */
docker push ouruser/sinatra


baseimage + Dockerfile (instruction ex: run, add etc) = new image

docker build -f <dockerfile> <context dir> -t <repository/tag> /* Build an image from DockerFile and context dir - $PATH, $URL */
docker build -t ouruser/sinatra:v2 . /* Build an image from a Dockerfile */

*DockerFile will have below instructions:
   FROM ubuntu:<tag> /* one per image */
   MAINTAINER publisher_name
   RUN [...JSON...] /* runs the command & commits the image. creates a layer. */
   CMD [...JSON... ] /* can be only one per docker file */
   LABEL [...JSON... ] /* Metadata to a file. Key/Value pairs */
   EXPOSE [<port>...]
   ENV
   ADD ["<src>",... "<dest>"]  /* Copies files form src to $WORKDIR/dest. Uses URL's too. */
   COPY ["<src>",... "<dest>"]  /* Copies files form src to $WORKDIR/dest. NO URL's. */
   ENTRYPOINT ["executable", "parm1", "parm2"] /*  */   
   VOLUME ["JSON list of dirs"] /* creates a mount point with the specified name */
   WORKDIR /* sets current working dir */
 

PYTHON
--------

RHEL5 VMWare workstation

import os
os.system('ls -ltr');

  
LDAP
-----
phpLDAPAdmin /* Web based LDAP client */
ldapvi 

/etc/openldap/slapd.conf  - ACL's



**Notes
---------
RHEL - 6.1  AIX - 6  Solaris - 11  Ubuntu - 13

package - yum apache info, apt-get 
service - service status apache

ckhconfig - for run levels (0-6) on uinux 
usermod -L -e /* disable a user */
lsblk - list blocks


AWS Notes
---------
ec2 - AWS linux - i-5c0a75e2
Indtance ID - i-5c0a75e2
public DNS - ec2-107-23-14-72.compute-1.amazonaws.com

Security Group: sg-63531e05

ec2-user@ec2-107-23-14-72.compute-1.amazonaws.com

ec2-user@ec2-54-208-165-147.compute-1.amazonaws.com



yes > /dev/null &


killall yes


https://www.youtube.com/watch?v=-S2g_YJp1pQ

pv
Access Key ID:
AKIAJTNB5TDMISNJABWQ
Secret Access Key:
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



AWS CodeDeploy
   - Create an application
   - create deployment group 
      - app name
      - deployment group name
      - deployment-config-name CodeDeployDefault.OneAtATime
      - ec2-tag-filters Key=, Value=, Type=KEY_AND_VALUE
      - service-role-arn (given the IAM role to CodeDeploy so it can create instances as per the role)
   - Create IAM Instance Profile (for the ec2 instances to download the artifacts and software from S3 bucket ot GUTHUB)
   - spin ec2 instances (passing teh image-id, instance-type and iam-instance-profile)
   - create tags for the ec2 running instances
   - Application Specification (appspec.yml define it in as part of your code artifacts)
       - has version, os, files: source/destination, hooks: ApplicationStop/BeforeInstall/ApplicationStart scripts locations
    
   Start => *ApplicationStop => DownloadBundle => *BeforeInstall => Install => *Afternstall => *ApplicationStart => *ValidateService => End
   - aws deploy 

bigparserapp-test-env.elasticbeanstalk.com

CNAME SWAP - You can use a custom domain for your Elastic Beanstalk application, such as http://myapp.example.com, by creating a CNAME with your DNS provider that maps your custom domain name to your Elastic Beanstalk URL


https://docs.aws.amazon.com/cli/latest/reference/autoscaling/index.html

*CLI - http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html


http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

*LAMP example - http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

meta-data - http://169.254.169.254/latest/meta-data/
user-data - http://169.254.169.254/latest/user-data
dynamic data - http://169.254.169.254/latest/dynamic/

/var/log/cloud-init.log




aws autoscaling create-launch-configuration --image-id <PRIVATE_AMI> --instance-type m1.medium --key master --group webserver-security-group --user-data-file /home/user/bin/bootstrap.sh --launch-config my-lc-1


Cloud Formation
-----------------
Template for Tomcat - http://callistaenterprise.se/blogg/teknik/2013/01/17/set-up-a-tomcat-server-on-aws-using-cloudformation-2/




Mongo DB (3.2) Port:27017 
--------------------------

/etc/rc.d/init.d/mongod - init script to start/stop/restart mongod
/etc/mongod.conf 

mongodb-org,mongodb-org-server,mongodb-org-shell,mongodb-org-mongos,mongodb-org-tools

Installing MongoDb on RHEL - https://docs.mongodb.org/getting-started/shell/tutorial/install-mongodb-on-red-hat/



SSH Private key publick key
----------------------------
https://www.linode.com/docs/security/use-public-key-authentication-with-ssh


POSTMAN
--------
http://www.getpostman.com/docs/requests

JPA ORM
----------------
http://howtodoinjava.com/2015/04/06/spring-hibernate-jpa-configuration-example/