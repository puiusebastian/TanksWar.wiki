Setting up TanksWar is a 4 step process:
1. [Setup MySQL server](https://github.com/puiusebastian/TanksWar/wiki/Setup-Guide#step-1-setup-mysql-server)
2. [Setup Apache Tomcat server](https://github.com/puiusebastian/TanksWar/wiki/Setup-Guide#step-2-setup-apache-tomcat-server)
3. [Run Web Services Server](https://github.com/puiusebastian/TanksWar/wiki/Setup-Guide#step-3-run-web-services-server)
4. [Run Web Server](https://github.com/puiusebastian/TanksWar/wiki/Setup-Guide#step-4-run-web-server)
## Step 1: Setup MySQL server
Create a database names "tanks_war" on the server. To create the necessary tables and populate them, run the sql script which can be found at https://github.com/puiusebastian/TanksWar/blob/master/TanksWarWebServices/src/webservices/tanks_war.sql

Run MySQL server on port 3306.

## Step 2: Setup Apache Tomcat server
Install and configure [Apache Tomcat](http://tomcat.apache.org/).

Make sure Apache Tomcat is running on port 8888.

## Step 3: Run Web Services Server
Run the java application called TanksWarWebServices on Apache Tomcat.

## Step 4: Run Web Server
Run the java application called TanksWarServer on Apache Tomcat.

## The TanksWar setup is complete
If all the steps were followed, you should be able to acces the application at the following link: http://localhost:8888/TanksWarServer/