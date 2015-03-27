# Getting Started
In order to get started, if you are an experienced yeoman developer, please, work your magic and follow your normal development style.  

## Developer Tools needed
- nvm

## Getting setup locally
By following these instructions, you will be able to get your environment up and running.

- brew install nvm
    - after installing nvm, follow the instructions to update your local profile appropriately
- nvm install stable
- nvm use stable
- npm install
- npm install --global yo bower grunt-cli generator-cg-angular generator-karma
- bower install
- grunt serve

After following these instructions, you should have a locally running instance of the application.

## Making sure application works with Docker
IN order to make sure that the application works properly with Docker, you can do the following:

- docker run -v ${path_to_source_control}/conference_webapp:/usr/share/nginx/html:ro -d -P --name web nginx 
- docker ps to see where it mapped your ports
- open a browser to that location using the docker ip 
    - boot2docker ip - will show you the ip address of your docker instance.
