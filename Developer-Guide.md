The Developer’s Guide explains, to anyone who is interested in the project, how to install any prerequisite tools and libraries, download the sources, and then build, run, and test the system. It also discusses the design of the system.
# Prerequisites

* ## Java8
Java JDK can be downloaded from [https://java.com/en/download/](https://java.com/en/download/). Please make sure to install version 8. This can be confirmed by running the command, java-version on the command line. The output will look as follows:

* ## Play! Framework
This project was developed using Play framework version 2.3.8. It can be installed from [here](https://www.playframework.com/download). The required documentation is present [here](https://www.playframework.com/documentation/2.3.x/Home).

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

