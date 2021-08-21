Welcome to the springboot-reddit-clone wiki!
# Pre-requisites:
* Java 8+ (better 11)
* IntellJ IDEA
* MySQL Workbench

# Project setup

## Database setup
* Open MySQL workbench, create a connection with name, then insert username and password you like. Here I input root username and password.
* Click on Schema then right click -> Create schema
* Give the schema the name and remember it
Note: Database will be created when we run the Spring Boot app so we can let if empty for now.

## SMTP server:
* Go to https://mailtrap.io/
* Sign up with your email/Github account as you want
* After signup and give Mailtrap the permission it needs, we land to the inbox, where you can find username and password.

## Project cloning:
* You can try to clone my project or start it from scratch and follow the details in document. For cloning, link repo: https://github.com/hienhoangminh/springboot-reddit-clone

## Configuration:
* Update the application.properties file with information of your db connection as well as Mailtrap credentials info.

## Running:
* To start the project, just right click on SpringRedditCloneApplication > Run