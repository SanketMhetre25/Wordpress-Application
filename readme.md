# WordPress Application Introduction

This project demonstrates the deployment of a WordPress application on an AWS Amazon Linux EC2 server using the Apache HTTPD web server. The main objective of this project is to understand cloud hosting, web server configuration, database connectivity, and website deployment in a real-world environment.

In this project, I launched an Amazon Linux EC2 instance on AWS and configured the Apache HTTPD server to host the WordPress application. I also connected the server with a MariaDB database and configured the required services to make the website accesseble through a web browser, including Incognito Mode access for testing public availability.

# Architecture Diagram

![alt text](<a digram.png>)

# Project Steps

## Step 1: Launch EC2 Instance And Connect

I launched a new AWS EC2 Amazon Linux instance named WordPress Server and connected to the server using my SSH key file my-key1.pem through the terminal.

![](<lounch instance.png>)
![alt text](<connect server.png>)

## Step 2: Create lamp.sh File

I created a lamp.sh script file to install all the required services such as Apache HTTPD, MariaDB, PHP, and PHP-FPM automatically.

![alt text](<lamp.sh file.png>)

## Step 3: Run lamp.sh File

I executed the script using the command:

sudo bash lamp.sh

After running the script, all required services were installed and enabled successfully. I also checked the status of httpd, mariadb, and php-fpm services.

![alt text](server-status-1.png)

## Step 4: Install Connector

I moved to the /var/www/html/ directory and installed the required database connector files to establish a secure connection between the server and the database.

cd /var/www/html/

![alt text](<connector install-1.png>)

## Step 5: Download WordPress

Inside the /var/www/html/ directory, I downloaded the latest WordPress package using the following command:

sudo wget https://wordpress.org/latest.tar.gz

Then, I extracted the compressed .tar.gz file using:

tar -xzvf latest.tar.gz

![alt text](<install wordpress.png>)

## Step 6: Create Database

I logged into MariaDB/MySQL using:

sudo mysql

Then, I set the root password and created a new database for WordPress.

ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
CREATE DATABASE wordpress;

![alt text](<database create.png>)

## Step 7: Set Permissions on WordPress Directory

I changed the ownership and permissions of the WordPress directory from root to apache so the web server could access the files properly.

cd /var/www/html/wordpress
sudo chown -R apache:apache wordpress

![alt text](<permission change.png>)

## Step 8: Access WordPress Application

I opened my local machine browser in Incognito Mode and accessed the WordPress application using the EC2 public IP address.

Example:

http://54.198.80.81/wordpress

The WordPress setup page opened successfully.

![alt text](<access wordpress.png>)

## Step 9: Create Website

After accessing the WordPress setup page, I entered the website title, username, password, and other required information. Finally, I logged into the WordPress dashboard and created my website successfully.

![alt text](<website create.png>)

## WordPress Project Summary

This project demonstrates the deployment of a WordPress website on an AWS Amazon Linux EC2 server using the Apache HTTPD web server. The main goal of this project was to learn cloud hosting, web server setup, database configuration, and website deployment in a practical environment.

In this project, I launched an EC2 instance, installed Apache, MariaDB, PHP, and WordPress, and configured all required services successfully. I also connected the WordPress application with the database and managed file permissions for secure hosting.

Finally, I accessed the website through a web browser using the EC2 public IP address and completed the WordPress website setup successfully.