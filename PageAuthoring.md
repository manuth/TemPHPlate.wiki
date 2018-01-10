# Page Authoring
If you want to script your pages using PHP or if you want to provide your own templates and classes, please have a look at the ["Programming PHP"][PHP]-Guide at first, since `TemPHPlate` has a number of special behaviours which are intended to make PHP-programming easier for you.

## About Pages
Pages are the content displayed in your browser when requesting a website.  
They are saved to the `/Pages/`-folder. You can write pages in whatever file-format you want such as:

  -  Object-oriented `PHP` (`.php`)
  - `PHP`-Script (`.inc.php`)
  - `Markdown` (`.md`)
  - `HTML` (`.html`)
  - `Plain Text` (no markup) (`.txt`)

Generally there are two different kinds of pages:  
The ones that are written in object-oriented `PHP` and all the others.

## Creating Pages
### Creating Pages in OOP-`PHP`
Object-Oriented PHP-Pages are classes which **must** implement from the `System\Web\IDrawable`-interface.    
It's recommended to do this by deriving from the `System\Web\Page` class.

Additionally Pages must be declared inside of one of following namespaces:
  - `\ManuTh\TemPHPlate\Pages`
  - `\Pages`
  - `\MyCompany\MyWebsite\Pages`

#### Creating a Drawable Content
You can either create a class implementing the `System\Web\IDrawable`-interface or a class inheriting the `System\Web\Drawable`-class.

  - When implementing the `IDrawable`-interface you must provide a method called `Draw` which **returns** the content as a string
  - When inheriting the `Drawable`-class you must provide a method called `DrawInternal` which **echos** the content

When implementing the `System\Web\IDrawable`-interface your page will have no styles, no theme, no template etc.  
This is desirable when creating JSON- or REST-APIs or something like that.

These example classes show you how to create a drawable content from scratch by implementing `IDrawable` or inheriting `Drawable`:

`/Pages/Example.php`:
```php
namespace MyCompany\MyWebsite\Pages;
use System\Web\IDrawable;
{
    class Example implements IDrawable
    {
        /**
         * Draws the object.
         *
         * @return string
         * The content of the drawn object.
         */
        public function Draw() : string
        {
            return "<h1>Hello World</h1>";
        }
    }
}
```

`/Pages/Example.php`
```php
namespace MyCompany\MyWebsite\Pages;
use System\Web\Drawable;
{
    class Example extends Drawable
    {
        /**
         * Draws the object.
         * 
         * @return void
         */
        protected function DrawInternal()
        {
            echo "<h1>Hello World</h1>";
        }
    }
}
```

#### Creating Pages
Pages provide much functionalities such as assigning a design and setting basic properties.  
You may want to set these properties inside the constructor of your class:

`/Pages/Example.php`
```php
namespace MyCompany\MyWebsite\Pages;
use System\Web\Page;
use System\Globalization\CultureInfo;
use System\Web\StyleDefinition;
use System\Web\ScriptDefinition;
use System\Web\StyleCollection;
use System\Web\ScriptCollection;
use ManuTh\TemPHPlate\Templates\BootstrapTemplate;
{
    class Example extends Page
    {
        /**
         * Gets the head of the content.
         *
         * @return string
         */
        public function getHead() : string
        {
            /* Prevent this page from getting indexed */
            return parent::getHead().'
                <meta name="robots" content="noindex,nofollow" />';
        }

        /**
         * Initializes a new instance of the `Example`-class.
         */
        public function Example()
        {
            $this->Title = "Example";
            $this->Locale = new CultureInfo("de-CH");
            $this->Icon = "alt_favicon.ico";
            $this->AppleTouchIcon = "my_awesome_icon.png";
            $this->StyleDefinitions->Add(StyleDefinition::FromFile("assets/css/awesome.css"));
            $this->ScriptDefinitions->Add(ScriptDefinition::FromFile("assets/js/color-picker.js"));
            $this->Template = new BootstrapTemplate($this);
        }

        protected function DrawInternal()
        {
            echo "<h1>This is an Example</h1>";
        }
    }
}
```

### Other Ways to Create Pages
There are a several other ways to create pages.  
All the other kinds of pages allow you to set properties and custom variables by providing a YAML-header:

```md
---
Title: Hello World
Template: BootstrapTemplate
CustomVariable: Value
---
Content...
```

You can define a template by setting the `Template`-property.  
You can either provide a fully qualified class-name or just the name of the class.

If you provide the name of the class only, TemPHPlate will autoatically search for the Template-class inside the namespaces `ManuTh\TemPHPlate\Templates`, `MyCompany\MyWebsite\Templates` and `Templates`.

#### Creating Pages using PHP-Scripts
You may want to create pages using PHP-snippets rather than object-oriented PHP.  
Create a PHP-file with an `.inc.php`-extension in order to do so.

You can access the YAML-data using `$this->Data['{ Key-Name }']`.

A PHP-snippet representing a page may, for example, look like this:

`/Pages/Example.inc.php`
```php
---
Template: BootstrapTemplate
Title: Home
Test: Hello World
---
<h1><?=$this->Data['Title']></h1>
<p>
    <?php
        echo $this->Data['Test'];
    ?>
</p>

<?php
    use MyAwesomeApp\Connection;

    $posts = Connection::GetPosts();

    foreach ($posts as $post)
    {
        echo '<p>'.$post->Content.'</p>';
    }
?>
```

#### Creating Pages using Markup-Languages
Markup-languages such as MarkDown, HTML and plain text are supported, too.  
Plain text-files (`.txt`) don't support markup. All characters and new lines are escaped.

You can insert YAML-variables using `{{ Key-Name }}` and PHP-Snippets using `{% Insert PHP-Code here... %}`.

Example:

```md
---
Title: Hello World
Toc: toc.json
---
# {{ Title }}

{%
    if (file_exists($this->Data['Toc']))
    {
        $toc = json_decode(file_get_contents($this->Data['Toc']));

        if ($toc)
        {
            echo '# Contents'.PHP_EOL;

            foreach ($toc as $entry)
            {
                echo '  - '.$entry.PHP_EOL;
            }
        }
    }
%}
```

## Conclusion
Congrats - you now know about each way to create new pages.  
Now you may wanna know how to adjust the appearance of your pages by creating new templates.

Head over to [Template Authoring][TemplateAuthoring] in order to do so.

<!--- References -->
[PHP]: ./ProgrammingPHP
[TemplateAuthoring]: ./TemplateAuthoring