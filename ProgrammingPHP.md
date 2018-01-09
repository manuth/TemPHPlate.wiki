# Programming PHP

This section is about TemPHPlate's features related to PHP.  
TemPHPlate provides many PHP-features such as:

  - Auto-loading PHP-files
  - Constructors and constructor-overloading
  - Properties
  - Method-overloading
  - Enums
  - Additional classes

This section also contains many `Do`'s and `Do Not`'s for the best experience with TemPHPlate.

## Namespaces

Namespaces **must** be equal to the path the path where the php-file is located.  
Examples:

| Class                                           | Path                              |
| ----------------------------------------------- | --------------------------------- |
| `\System\Web\WebRequest`                        | `/System/Web/WebRequest.php`      |
| `\ManuTh\TemPHPlate\Templates\MaterialTemplate` | `/Templates/MaterialTemplate.php` |
| `\My\Namespace\Pages\Login`                     | `/Pages/Login.php`                |

If you don't follow this guideline you need to [`require`][PHPRequire] your php-files on your own.

## Constructors
In order to use this feature your class needs to inherit the `System\Object`-class provided by TemPHPlate.  
In TemPHPlate constructors are named like its class and optionally a random digit at the end rather than `__construct`.

So let's say you created a class called `Test` then its constructors would look like this:

```php
use System\Object;

/**
 * A test-class.
 */
class Test extends Object
{
    /**
     * Initializes a new instance of the `Test` class.
     *
     * @param string $name
     * The name of the object.
     */
    public function Test(string $name)
    {
        $this->Base();
    }
}
```

You can perform a constructor-class to the class itself using `$this->This()` or its base-class using `$this->Base()`.

If your constructor neither calls a `This`-constructor nor a `Base`-constructor TemPHPlate will try to call an accessible parameterless base-constructor. If the parent class contains one or more constructors and if none of them is accessible and parameterless TemPHPlate will trigger an error.

### Constructor-Overloading
Like said in the section above Constructors can optionally end with a digit. Using this naming-system you're able to overload constructors:

```php
use System\Object;

/**
 * A test-class.
 */
class Test extends Object
{
    /**
     * @var string $Name
     */
    private $Name;

    /**
     * Initializes a new instance of the `Test` class with a name.
     *
     * @param string $name
     * The name of the object.
     */
    public function Test(string $name)
    {
        $this->Name = $name;
    }

    /**
     * Initializes a new instance of the `Test` class.
     */
    public function Test2()
    {
        $this->This("DefaultName");
    }
}
```

So you cann now initialize new instances of the `Test` class either with no parameters or with one string parameter.

```php
$test1 = new Test(); // This will call `Test::Test2()`.
$test2 = new Test("Hello World"); // This will call `Test::Test()`.

echo $test1->Name.'<br />';
echo $test2->Name;

/**
 * Output:
 *     DefaultName
 *     Hello World
 */
```

## Properties
One of PHP's bigger disadvantages is: there are no properties.  
Sometimes you may want to program properties rather than store values into fields.  
Properties are also useful in order to make some fields read-only.

You can write getters by creating methods called `get{PropertyName}` and setters by creating methods called `set{PropertyName}`.  
You can then invoke properties using `$variable->{PropertyName}`.  
**When invoking properties accessors are considered!**

Example:

```php
use System\Object;

class TestList extends Object
{
    private $innerList = array();

    public Test()
    {
        $iterator = $this->Iterator;
    }

    public function getCount()
    {
        return iterator_count($this->Iterator);
    }

    public function setCount($value)
    {
        if (count($this->innerList) > $value)
        {
            $this->innerList = array_slice($this->innerList, 0, $value);
        }
    }

    protected function getIterator()
    {
        return function()
        {
            foreach ($innerList as $item)
            {
                yield $item;
            }
        };
    }
}

$list = new TestList();
echo $list->Count; // This will echo the number of elements in `$innerList`.
                   // This wont trigger an error, even if `getIterator()` is called inside `getCount()`, since protected properties are accessible within the class.
echo $list->Iterator; // This will trigger an error since `getIterator()` is protected.
$list->Count = 0; // This will clear `$innerList`.
```

## Method-Overloading
TemPHPlate allows you to create method-overloads, too.
Methods with overloads **must** have a random digit at the end of their names and unique signatures.

Example:

```php
use System\Object;

class Test extends Object
{
    public function DomSomething72(int $number)
    {
        echo "Test::DoSomething called with a number";
    }

    public function DoSomething0(string $text)
    {
        echo "Test::DoSomething called with a string";
    }
}

$test = new Test();
$test->DoSomething(82);
echo "<br />";
$test->DoSomething("Hello World");

/**
 * Output:
 *    Test::DoSomething called with a number
 *    Test::DoSomething called with a string
 */
```

## Enumerations
TemPHPlate also supports enumerations.  
Enums are pretty useful in many situations - they are a more comfortable alternative to IDs or magic numbers.

Just derive the `Enum` class and add some static fields in order to create an enum.

A normal enum-value looks like this:

```php
public static $Text;
```

Enum-values have an auto-generated value. You can optionally declare a specific value:

```php
public static $HTML = 10;
```

You can set or unset flags using the `SetFlag` and the `ClearFlag`-method. And determining their values using the `Value`-property.  
Please keep in mind that all your enum values must be a power of 2 in order to work with flags properly.

Example:

```php
use System\Enum;

/**
 * Represents a document-type
 */
class DocType extends Enum
{
    /**
     * @var DocType
     * no document-type.
     */
    public static $None = 0;

    /**
     * @var DocType
     * A text-document.
     */
    public static $Text = 1;

    /**
     * @var DocType
     * A markdown-document.
     */
    public static $MarkDown = 2;
    
    /**
     * @var DocType
     * An HTML-document.
     */
    public static $HTML = 4;

    /**
     * @var DocType
     * A PDF-document.
     */
    public static $PDF = 8;
}

$docType = DocType::$HTML;          // Assigning the Text-flag to `$docType`
echo $docType;                      // Output: "Text"
echo $docType->Value;               // Output: "1"
$docType->SetFlag(DocType::$PDF);   // Setting the HTML-flag
echo $docType;                      // Output: "Text, HTML"
$docType->ClearFlag(DocTyp::$HTML); // Clearing the Text-flag
echo $docType;                      // Output: "HTML"
```

## Additional Classes
TemPHPlate provides many useful classes allowing you to work with object-oriented PHP smoothly such as:

| Class         | Description                                                                                         |
| ------------- | --------------------------------------------------------------------------------------------------- |
| `ArrayList`   | A dynamic list that is easy to query.                                                               |
| `Dictionary`  | A list with mixed indexers that is easy to query.                                                   |
| `CultureInfo` | Represents a language.                                                                              |
| `Path`        | Provides function for paths such as path-combination, normalization and creation of relative paths. |
| `Enum`        | When derived makes you able to create enumerations.                                                 |
| `Environment` | Provides useful information such as the root-path of `TemPHPlate`.                                  |
| `Exception`   | A throwable object that supports all features named above.                                          |

Now that you know how to use the advantages and features provided by `TemPHPlate`,
please head back to [Page Authoring][PageAuthoring] in order to learn how to create pages.

<!-- References -->
[PHPRequire]: http://php.net/manual/de/function.require-once.php
[PageAuthoring]: ./PageAuthoring