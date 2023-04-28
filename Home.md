Welcome to the sprint3-PCL wiki!

This project has been made with main focus on Visual Studio Code IDE.
It is possible to open this project as container in VS Code and also to run it using docker 9maybe also podman but that was not tested).

Before running this project you need to have an instance of postresql database on internet. Then you need to create file .envfile in the root of the folder where enviromental variables specify username password and other parameters.

Then you can run it using docker by executing `docker build -t flask-app .` and `docker run -dp 5000:5000 --env-file .envfile flask-app`. Now you have a running instance of our application.