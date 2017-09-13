**The Configuration Folder:**
The configuration folder contains 4 files, environments.yml, pages.yml, selectors.yml, and settings.yml. 

**Environments.yml**
This file contains the information about the testing environments.  The syntax of the file is "Environment Name:" followed by the URL of the environment.  
Use this file to add new test environments or change existing ones.  The production environment is the default environment that will used, you can change this in the settings.yml file which is discussed later in this tutorial.

**Pages.yml**
This file contains information about navigation to specific pages and paths used while testing.  The file itself has a really good explanation of itself in the comments section, screenshot is pasted below.  Below that is a screen shot of a sample pages file.

**Selectors.yml**
This file is used to create selectors used in the test scripts. Selectors are used to select various things in the browser such as buttons, links, and even html elements.  Once again, the file has a really good explanation in the comments section.  Below that is a screen shot of a sample selector file using mainly CSS selectors.

**Settings.yml**
This file contains various settings used by the framework for testing. 
Here you can set such settings as the default environment to use from the environments file, driver setting allows you to choose whether or not you'd like cafe to actually open a browser, max and min wait time are useful when you're waiting for AJAX to load so the test doesn't fail while waiting, and mode allows you to be able to debug.
