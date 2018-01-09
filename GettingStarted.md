# Getting Started
## About TemPHPlate
So what is `TemPHPlate` about?  
TemPHPlate allows you to use provided templates containing things like menubars, footers, sidebars etc.  
You can also create them yourself. You can use them then in order to create pages with literally no effort.

TemPHPlate isn't a CMS. It's more like supposed to make it easier to you to program your website.

## What is a template?
A template basically is an HTML-fragment that wraps a page.  
A template can be wrapped by another template, too, which makes you able to extend, manipulate and adjust your templates in many different ways.

## Preparations
Before you can get started you have to set up your environment.  
In this section you will learn how set up the environment according to the [Requirements][SystemRequirements].

### Setting up AMP
At first you need a so-called "AMP"-environment which is the short form of "Apache/MariaDB/PHP".

Following AMP-installers are available for Windows:
  - Recommended: [WAMP]
  - [XAMPP]

For Unix- or macOS-users:  
[XAMPP] is also available for any other platform.

Please install one of those AMP-environments in order to get started.  
**Make sure PHP as of version 7.1.9 is included!**

If you just installed [WAMP] you need to swap the PHP-version [WAMP] is using.  
You can do this by clicking on [WAMP]'s tray-icon and opening following menu:

![WAMPPHPVersion]

Now your AMP-environment is ready for running TemPHPlate!  
In the next step you'll learn how to set up TemPHPlate.

## Setting up TemPHPlate

Grab the latest release of TemPHPlate - you can download it from [here][LatestTemPHPlate].  
Extract it into a folder inside your **WebRoot**.

For this wiki following path will be used as TemPHPlate's folder:

```
C:\wamp64\www\MyDemo\
```

Make sure your AMP-environment is running. Open up a web-browser and navigate to your TemPHPlate-root: "<http://localhost/MyDemo/>".

If nothing went wrong you should get a page looking like this:

![DefaultPage]

> ***Note:***  
> The ***WebRoot***-folder is mostly located in your AMP-Environment's install-path and is called `htdocs` or `www`.

### Package-Contents

After extracting the package you'll have a file-structure looking like this:

```
├───.htaccess
├───index.php
├───Pages
├───Properties
│   ├───Config.json
│   ├───MenuBar.json
│   └───Settings.php
├───System
├───Templates
└───vendor
```

The most important part of it are...
  - The `Templates`-folder
  - The `Pages`-folder

#### The Templates-Folder
This folder contains templates provided by TemPHPlate.  
Place Templates created yourself into this folder.

#### The Pages-Folder
Create all your pages into this folder in order to make them loading correctly.

### Configuring TemPHPlate

Open up `Config.json` with your favourite JSON-editor and set the namespace you use for your webpages and templates.

This wiki is written assuming you have your namespace set to:

```
MyCompany\MyWebsite
```

Now you may want to modify the menu-items inside the menu-bar of your page.  
Open up the `MenuBar.json`-file in order to do so.

Your JSON-Editor will autocomplete most parts of your json-file and provide information about the properties as long as you keep the
```json
{
    "$schema": "http://json.nuth.ch/TemPHPlate/menubar"
}
```

inside your JSON-file, since the autocomplete-info is provided by the schema.

At last you may want to customize some basic settings of your TemPHPlate-website.  
Head over to `Settings.php` in order to do so.

  - The `$Locales`-property provides a set of locales.  
    PHP will try to set each locale until success.
  - The `$Icon`-property represents the path to the default favicon.  
    This path is relative to the root of TemPHPlate.
  - The `$AppleTouchIcon` is the path to the default icon for iOS-bookmarks.
    This path is relative to the root of TemPHPlate.

Congrats! You successfully installed and configured your TemPHPlate.  
Now you may want to create your first page. Please open up ["Page Authoring"][PageAuthoring] in order to learn more of how to create pages.

<!--- References -->
[SystemRequirements]: ./#requirements
[WAMP]: http://www.wampserver.com/
[XAMPP]: https://www.apachefriends.org/
[LatestTemPHPlate]: https://github.com/manuth/TemPHPlate/releases/latest
[PageAuthoring]: ./PageAuthoring

<!--- Figures -->
[WAMPPHPVersion]: ./assets/images/GettingStarted/WAMPPHPVersion.png "This picture shows how to switch between PHP-versions in WAMP."
[DefaultPage]: ./assets/images/DefaultPage.png "The Default Page of TemPHPlate"