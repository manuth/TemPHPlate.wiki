# Template Authoring
Templates help you to completely change the look and feel of your pages.  
You can provide designs, predefined contents, headers, footers, tocs, breadcrumbs etc. using templates.

Templates are written in object-oriented PHP. They must derive from the `\System\Web\Template`-class.  
Additionally Pages must be declared inside of one of following namespaces:
  - `\ManuTh\TemPHPlate\Templates`
  - `\Templates`
  - `\MyCompany\MyWebsite\Templates`

## Templates
You may want to declare scripts and stylesheets inside the template-constructor.  
The `getHead()`-method, if provided, returns source-code that will be printed inside the `<head>`-tag.  
The `DrawWrapper()`-method draws the page while `$content` contains the rendered page.

Example:  
`/Templates/MyTemplate.php`
```php
<?php
    namespace MyCompany\MyWebsite\Templates;
    use System\Web\Template;
    use System\Web\WebContent;
    use System\Web\ScriptDefinition;
    use System\Web\StyleDefinition;
    {
        /**
         * Provides the most awesome template.
         */
        class MyTemplate extends Template
        {
            /**
             * Initializes a new instance of the `MyTemplate` class with a content.
             *
             * @param WebContent $content
             * The content this template is assigned to.
             */
            public function MyTemplate(WebContent $content)
            {
                $this->Base($content);
                $this->Renderer = new Rendering\MyRenderer();
                $this->StyleDefinitions->AddRange(
                    array(
                        StyleDefinition::FromFile('/assets/css/styles.css'),
                        StyleDefinition::FromCode('html { height: 100%; }')));
                $this->ScriptDefinitions->Add(ScriptDefinition::FromFile('https://code.jquery.com/jquery-3.2.1.slim.min.js'));
            }

            /**
             * @ignore
             */
            public function getHead()
            {
                return '<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">';
            }
            
            /**
             * Draws the object.
             *
             * @return void
             */
            protected function DrawWrapper($content)
            {
                $this->Render($this->MenuBar);
                echo '
                    <div class="container">
                        <h1>'.$this->Content->Title.'</h1>';
                echo $content;
                echo '
                    </div>';
            }
        }
    }
?>
```

As you can see in addition a new instance of the `Rendering\MyRenderer`-class is assigned to `$this->Renderer` which leads to the next topic:

## Renderers
A renderer is an object that renders controls such as menu-bars, menu-items, textboxes etc.  
You can create your own renderer by creating a class that derives from `\System\Web\Forms\Rendering\Renderer`.

Inside the class you just created you can create a `RenderComponent`-method for each component-class
you want your renderer to be able to render.

Example:
`/Templates/Rendering/MyRenderer.php`
```php
<?php
    namespace MyCompany\MyWebsite\Templates\Rendering;
    use System\Web\Forms\Rendering\Renderer;
    use System\Web\Forms\MenuItem;
    use System\Web\Forms\LinkedMenuItem;
    {
        /**
         * Provides the functionality to render awesome components.
         */
        class MyRenderer extends Renderer
        {
            /**
             * Renders a MenuItem.
             *
             * @param MenuItem $menuItem
             * The MenuItem that is to be rendered.
             * 
             * @return string
             * A string that represents the rendered item.
             */
            protected function RenderComponent3(MenuItem $menuItem) : string
            {
                return '
                    <li class="navbar-text">
                        '.htmlspecialchars($menuItem->Text).'
                    </li>';
            }
            
            /**
             * Renders a LinkedMenuItem.
             *
             * @param LinkedMenuItem $menuItem
             * The LinkedMenuItem that is to be rendered.
             * 
             * @return string
             * A string that represents the rendered item.
             */
            protected function RenderComponent4(LinkedMenuItem $menuItem) : string
            {
                return '
                    <li class="nav-item">
                        <a class="nav-link'.($menuItem->IsActive ? ' active' : '').'" href="'.htmlspecialchars($menuItem->URL).'"'.($menuItem->NewTab ? ' target="_blank"' : '').'>'.htmlspecialchars($menuItem->Text).'</a>
                    </li>';
            }
        }
    }
?>
```

Now that you finished this section you know all about TemPHPlate - congrats!