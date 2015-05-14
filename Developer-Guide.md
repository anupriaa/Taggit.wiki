The Developer’s Guide explains, to anyone who is interested in the project, how to install any prerequisite tools and libraries, download the sources, and then build, run, and test the system. It also discusses the design of the system.
# Prerequisite Tools and Libraries

* ## Java8
Java JDK can be downloaded from [https://java.com/en/download/](https://java.com/en/download/). Please make sure to install version 8. This can be confirmed by running the command, java-version on the command line. The output will look as follows:

* ## Play! Framework
This project was developed using Play framework version 2.3.8. It can be installed from [here](https://www.playframework.com/download). The required documentation is present [here](https://www.playframework.com/documentation/2.3.x/Home).

* ## PostgreSQL 9.3
PostgreSQL 9.3 can be installed by following the instructions [here](http://www.postgresql.org/download).
This version of PostgreSql should be used to match the current default version of PostgreSQL provided by Heroku.

* ## Alchemy API Key
A key will be required for the API used. It can be obtained from the [site](http://www.alchemyapi.com/api/register.html) for free. 

* ## Heroku Account and Heroku ToolBelt.
Getting started is easy.Go to [https://start.heroku.com/](https://start.heroku.com/) and follow the instructions to sign up. Then Install the [Heroku Toolbelt](https://toolbelt.heroku.com/) and Login.

    $ heroku login
    Enter your Heroku credentials.
    Email: adam@example.com
    Password (typing will be hidden):
    Authentication successful

* ##Third Party APIs
The project makes use of a few third party APIs. They can be found in the /lib/ directory.Currently the dependencies being used are:
* Alchemy API
* Json jar
* [Jsoup jar](http://jsoup.org/)

#Downloading, Building and Running the Application
1. Fork or download the application repository.
2. Open the Terminal window,  go to the path of the saved repository.
3. Run integration tests using the command 'activator test'.
4. Run the application with the command 'activator run'. This command ill build the application and start the web server.
5. Open your browser and go to 'http://localhost:9000/' to see the home page.

# Deploying the Application on Heroku
As afore mentioned, a heroku account will be required for this step. Once you have the account and have installed heroku toolbelt its pretty simple.
1. Open the terminal window and go to the directory where the repository is saved.
2. Type 'heroku create'.This command creates a new application with an HTTP (and HTTPS) endpoint and Git endpoint           for your application.
3. To deploy the application on heroku, type in 'git push heroku master'.
4. Retrieve your application at the specified URL.
5. To deploy gain after a few changes, just repeat step 4.

# Application Design
This application uses the Model-View-Controller design pattern in Play. 

## Model
The model currently has four entities- user information, entries, url information and keywords. As the name suggests, the user information stores the firstname, last name, email and password of the user. The password is stored in encrypted form. This table also stores the keyword cloud associated with each user.
The entries correspond to every url the user tags. Url information saves the information of the url tagged, like the type of url and the url id. The keyword entity saves the keywords associated with the tagged url.
The entity Relationship Diagram for this application is as follows:
![ER diagram](https://raw.githubusercontent.com/anupriaa/Taggit/master/doc/images/Taggit%20ER.png)

##View
View contains the scala html files corresponding to each page. It also has the form backing classes.Currently it has a search page where user can enter single or multiple keywords and it gets a list of urls associated with the keywords.

##Controller
The controller processes all the requests. It also performs different functions on the url to extract the relevant keywords from the url. To extract the keywords, it uses different APIs.The search request is sent using a POST request which retrieves the relevant urls associated with the keyword entered by the user.