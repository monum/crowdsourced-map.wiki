# How To Deploy

Before deploying the app there are a few basic things you want to do, we'll walk through them.  
But first let's look through the requirements:
* node & npm; To install dependencies and test the code locally you'll need node and npm
* Git(optional); You might want to have git installed so you can clone the project repository,

## Clone the repository
There are multiple ways to do this: 
 
if You use vscode 
  * Go to the project repository, click on the green button that says "code"
  * Copy the https link
  * open a new window, click the "clone git repository" option
  * paste the link in the input box

if you don't use vscode
  * Go to the project repository, click on the green button that says "code"
  * Copy the https link
  * open your terminal
  * type `git clone <link>`  
_Note_: replace `"<link>"` with the https link you copied

## Edit the app config
Some of the basic features of the app can be modified by editing the app config, in the project folder, go into the "src" folder and open the "app-config.json. Now we can start changing some basic features.

### The name property
You can change the name displayed at the top of app, by changing `name`.  
_Example_; I want the name to `my app`, I'll simply the name property to `"name": "my app"`

### The homepage property
This is what comes after the base url in the app's url  
_Example_; I want the homepage to `new-map`, I'll simply the name property to `"homepage": "/new-map"`  
_Note_; The value cannot have any space, special characters or numbers