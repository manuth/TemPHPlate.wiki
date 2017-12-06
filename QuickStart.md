# Quick Start
## Introduction
This short guide shows you how to get started as fast as possible.  
Before you can get started you need to set up your environment.

## Setting up the Environment
If you don't have an own web-server you can install TemPHPlate locally in order to try it out.  
In this section we're going to make sure everything listed under ["Requirements"][SystemRequirements] is installed on your PC.

  - Install an AMP-environment on your PC such as...
    - Recommended: [WAMP]
    - [XAMPP]
      - Make sure you have the `php_intl`-plugin enabled!  
        Please read [this blog-post][XAMPPIntl] for further instructions.
  - Grab a copy of TemPHPlate's latest release:  
      https://github.com/manuth/TemPHPlate/releases/
  - Extract the contents of the release-archive to your desired location inside your web-server's root-folder (mostly `htdocs` or `www`).

Please make sure your AMP-environment is running PHP as of version **7.1.9**.

After performing these steps you're done with setting up your environment.  
Open up your web-browser and navigate to the root folder where you extracted your TemPHPlate release-archive.

If everything went well you'll get a page looking like this:

![DefaultPage]

## Adjusting the namespace
All pages, templates and classes you create using PHP must be in a certain namespace.  
In this step you'll learn how to adjust the namespace.

Open up `/Properties/Config.json` using your favourite text-editor and change the `Namespace`-property to whatever namespace you want to use.

The naming-convention is as followed:

```
{ CompanyName }\{ SolutionName }
```

> ***Note:***  
> Read more about namespaces [here][PHPNamespaces]!

## Adjusting the menubar
Open up `/Properties/MenuBar.json`.  
Edit the menu-items with your favourite JSON-editor.

## Creating a new page
Now you can create your first very own page.  
Create a new file inside the folder `/Pages/`.

Have a look at the [Basic Templates](#basic-templates)-section for help.

You can create following kinds of files:  
  - An object-oriented `PHP`-file (`.php`)
  - A `Markdown`-file (`.md`)
  - A `PHP`-snippet (`.inc.php`)
  - An `HTML`-page (`.html`)
  - A `Plain Text`-file (no markup) (`.txt`)

Open up your browser and navigate to `{ TemPHPlate-root }/{ The file-name (without extension) }` in order to see the result.

That's it!  
You made it through the "Quick Start"-guide!  
Head over to the ["Getting Started"][GettingStarted]-page if you want to learn more about TemPHPlate.

## Basic Templates

> `Markdown`-file (`.md`)
> ```md
> ---
> Template: BootstrapTemplate
> Title: Markdown
> ---
> 
> <h1 class="display-4">{{ Title }}</h1>
> 
>   - This File is written in Markdown
>   - Markdown is very easy to use
> 
> ## This is a heading
> {%
>     echo $this->Data['Title'].'<br />';
>     for ($i = 0; $i < 3; $i++)
>     {
>         echo $i.'<br />';
>     }
> %}
> ```

> `PHP`-snippet (`.inc.php`)
> ```php
> ---
> Template: BootstrapTemplate
> Title: PHP
> ---
> <?php
>     echo '<h1>'.$this->Data['Title'].'</h1>';
>     echo '
>         <p>
>             This is a page written in php.
>         </p>';
> ?>
> ```

> `HTML`-page (`.html`)
> ```html
> ---
> Template: BootstrapTemplate
> Title: HTML
> ---
> <h1>{{ Title }}</h1>
> <p>
>     Lorem ipsum dolor sit amet,
>     consetetur sadipscing elitr,
>     sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
>     At vero eos et accusam et justo duo dolores et ea rebum.
>     Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
>     Lorem ipsum dolor sit amet,
>     consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
>     At vero eos et accusam et justo duo dolores et ea rebum.
>     Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
> </p>
> ```

> `Plain Text` (`.txt`)
> ```
> # Plain <i>Text</i>
> This is plain text...
> Plain text-files don't support any kind of markup (not even html)
> ```

> Object-Oriented `PHP` (`.php`)
> ```php
> <?php
>     namespace { Your Namespace }\Pages;
>     use System\Web;
>     use ManuTh\TemPHPlate\Templates\BootstrapTemplate;
>     {
>         class { FileName (without extension) } extends Web\Page
>         {
>             public function Page()
>             {
>                 $this->Template = new BootstrapTemplate($this);
>             }
> 
>             protected function DrawInternal()
>             {
>                 echo '
>                     <div class="container">
>                         <h1>TemPHPlate</h1>
>                     </div>';
>             }
>         }
>     }
> ?>
> ```

<!--- References -->
[SystemRequirements]: ./#requirements
[WAMP]: http://www.wampserver.com/
[XAMPP]: https://www.apachefriends.org/
[XAMPPIntl]: http://www.ivangabriele.com/php-how-to-install-intl-extension-in-xampp/
[PHPNamespaces]: ./ProgrammingPHP#namespaces
[GettingStarted]: ./GettingStarted

<!--- Figures -->
[DefaultPage]: ./assets/images/DefaultPage.png "The Default Page of TemPHPlate"