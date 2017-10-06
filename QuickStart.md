# Quick Start

This short guide shows you how to get started as fast as possible.  
Before you can get started you need to set up your environment.

## Setting up the Environment

In this section we're going to make sure everything listed under [SystemRequirements] is installed on your PC.

  - Install an AMP-environment on your PC such as...
    - [XAMPP]
    - [WAMP] \(You'll need to update WAMP's PHP-version t0 7.1.9 using [this Guide][WampUpgrade]\)
  - Grab a copy of TemPHPlate's latest release:  
      https://github.com/manuth/TemPHPlate/releases/
  - Extract the contents of the release-archive to your desired location inside the `htdocs`/`www`-folder

After performing these steps you're done with setting up your environment.  
Open up your web-browser and navigate to the root folder where you extracted your TemPHPlate release-archive.

If everything went well you'll get a page looking like this:

![BlankPage]

## Adjusting the namespace
Open up `/Pages/Page.php` and `/Properties/Config.json` using your favourite text-editor and change the namespace to whatever namespace you want to use.

The naming-convention is as followed:

```
{ CompanyName }\{ SolutionName }
```

## Adjusting the menubar
Open up `/Properties/MenuBar.json`.  
Edit the menu-items with your favourite JSON-editor.

## Creating a new page

Now you can create your first very own page.  
Create a new file inside the folder `/Pages/`.

Have a look at the [Basic Templates](#basic-templates)-section for help.

You can create following kinds of files:  
  - An object-oriented PHP-file (`.php`)
  - A `Markdown`-file (`.md`)
  - A PHP-snippet (`.inc.php`)
  - An HTML-page (`.html`)
  - A plain text-file (no markup) (`.txt`)

Open up your browser and navigate to `{ TemPHPlate-root }/{ The file-name (without extension) }` in order to see the result.

That's it!  
You made it through the "Quick Start"-guide!  
Head over to the ["Getting Started"][GettingStarted]-page if you want to learn more about TemPHPlate.

## Basic Templates

`Markdown`-file (`.md`)
```md
---
Template: BootstrapTemplate
Title: Markdown
---

<h1 class="display-4">{{ Title }}</h1>

  - This File is written in Markdown
  - Markdown is very easy to use

## This is a heading
{%
    echo $this->Data['Title'].'<br />';
    for ($i = 0; $i < 3; $i++)
    {
        echo $i.'<br />';
    }
%}
```

PHP-snippet (`.inc.php`)
```php
---
Template: BootstrapTemplate
Title: PHP
---
<?php
    echo '<h1>'.$this->Data['Title'].'</h1>';
    echo '
        <p>
            This is a page written in php.
        </p>';
?>
```

HTML-page (`.html`)
```html
---
Template: BootstrapTemplate
Title: HTML
---
<h1>{{ Title }}</h1>
<p>
    Lorem ipsum dolor sit amet,
    consetetur sadipscing elitr,
    sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
    At vero eos et accusam et justo duo dolores et ea rebum.
    Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
    Lorem ipsum dolor sit amet,
    consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua.
    At vero eos et accusam et justo duo dolores et ea rebum.
    Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.
</p>
```

Plain Text (`.txt`)
```
# Plain <i>Text</i>
This is plain text...
Plain text-files don't support any kind of markup (not even html)
```

Object-Oriented PHP (`.php`)
```php
<?php
    namespace { Your Namespace }\Pages;
    use System\Web;
    use ManuTh\TemPHPlate\Templates\BootstrapTemplate;
    {
        class { FileName (without extension) } extends Web\Page
        {
            public function Page()
            {
                $this->Template = new BootstrapTemplate($this);
            }

            protected function DrawInternal()
            {
                echo '
                    <div class="container">
                        <h1>TemPHPlate</h1>
                        <p>
                            <img src="./meme.jpg" />
                        </p>
                        <p>
                            Next you may wanna edit your menu-bar.<br />
                            Open up <code>/Properties/MenuBar.json</code> for doing so.
                        </p>
                    </div>';
            }
        }
    }
?>
```

<!--- References -->
[SystemRequirements]: ./#requirements
[XAMPP]: https://www.apachefriends.org/download.html
[WAMP]: [http://www.wampserver.com/]
[WampUpgrade]: https://john-dugan.com/upgrade-php-wamp/
[BlankPage]: ./assets/images/QuickStart/Blank.png
[GettingStarted]: ./GettingStarted