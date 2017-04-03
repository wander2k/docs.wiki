## Overview

- Overall, we’re using the Yii-2 Core Framework Code Style with our own personal preferences superseding. This can be summarized as “PSR-2 plus whatever we liked”.
- Files MUST use <?php
- There SHOULD be a newline at the end of file.
- Files MUST use only UTF-8 without Byte Order Mark (BOM, used to determine endian-ness).
- Code MUST use tabs instead of spaces for indentation.
- Class and method open curly braces MUST be on the same line as the class and method declaration.
- Class names MUST be declared in StudlyCaps.
- Class constants MUST be declared in all upper case with underscore separators.
- Methods MUST be declared in camelCase.
- Property names MUST be declared in camelCase.
- Property names MUST start with an initial underscore if they are private.
- elseif MUST BE used instead of else if.

## Files

All PHP files MUST either define symbols (classes, constants, etc.) or cause side-effects (generate output, save data to a DB, etc). PHP templates are the exception to the rule.

### Tags

- PHP code MUST use <?php ?>; it MUST NOT use PHP short tags or echo tags.
- PHP files MUST only contain PHP code and should not having a trailing ?>
- To reiterate from the Overview, PHP templates are the exception.
- Trailing spaces or tabs MUST NOT be added to the end of the lines.

### Character Encoding

PHP code MUST use only UTF-8 without Byte Order Mark (BOM, used to determine endianness).

## Namespaces

To summarize, please adhere to the Autoloading (PSR-0) Standard for namespaces.

A fully-qualified namespace MUST have the following structure: 

```
\<Vendor Name>\(<Namespace>\)*<Class Name>
```

- Each namespace MUST have a top-level namespace (“Vendor Name”).
- Each namespace can have as many sub-namespaces as it wishes.
- Each namespace separator is converted to a DIRECTORY_SEPARATOR when loading from the file system.
- Each underscore character in the CLASS NAME is converted to a DIRECTORY_SEPARTOR. The underscore character has no special meaning in the namespace.
- The fully qualified namespace and class is suffixed with .php when loading from the file system.
- Alphabetic characters in vendor names, namespaces, and class names belonging to Composer modules may be of any combination of lower case and upper case.
- Internally defined namespaces MUST adhere to internal standards.

## Class Names

- Class names MUST be declared in StudlyCaps. For example, View, ImageController.

## Classes, Interfaces, and Traits

- All classes MUST belong to a namespace.
- The class file MUST be suffixed with the PHP file extension.
- Classes MUST be named using StudlyCaps.
- The opening curly brace MUST always be written on the same line as the class name.
- Every class MUST have a documentation block that conforms to phpdoc standard.
- Any completed module that you write yourself should be given a complete docblock.
- Helpers and core Yii components do not be given a complete docblock (you do not have to attribute it).
- All code in a class MUST be indented with a single tab minus what’s in the method.
- For a given PHP class file, there MUST only be one class.
- Class name MUST match file name.
- Class name (with namespace) should match directory structure (except Composer modules).
- Class extends and implements MUST be declared on the same line as the class declaration.
- Instead of using PHP traits, you MUST use Behaviors. See the following for the reasons: http://www.yiiframework.com/doc-2.0/guide-concept-behaviors.html#comparing-behaviors-with-traits

### Reserved Words

The following words have particular meanings in the Yii framework and MUST be used appropriately: `Action`, `Application`, `Behavior`, `Component`, `Controller`, `Event, `Filter`, `Helper`, `Model`, `Module`, `Object`, `Trait`, `View`, and `Widget`.

### Global Variables and Constants

Do NOT use global variables and constants.

### Functions

Do NOT declare global functions. Equivalent functionality MUST belong to a Helper class.

### Constants

Class constants MUST be declared in all uppercase with underscore separators.

### Properties

DO NOT use var properties. When declaring public class properties, you MUST use the public keyword explicitly.
Public, private, and protected variables MUST be declared at the top of the class before any method declarations.

The order of property declaration in a class SHOULD be ascending from public over protected to private.
For better readability, there SHOULD be no blank lines between property declarations and two blank lines between property and method declaration sections.

- Private properties MUST be named like $_varName (underscore first).
- Protected properties SHOULD be named like $_varName (again, underscore first).
- Public class properties and standalone variables MUST be named using $camelCase with the first letter lowercase.
- Descriptive names SHOULD be used for your variables.

### Methods

- Methods MUST be named using camelCase with the first letter lowercase.
- Names SHOULD be descriptive by themselves indicating the purpose of the method.
- Class methods MUST declare visibility using private, protected, and public modifiers.
- The opening curly brace of a method MUST be on the same line as the method declaration.
- Static methods MUST not affect state.

### Doc Blocks

- @param and @return MUST be declared types as boolean, integer, string, array, mixed, or null. You can use a class name as well such as ArticleController. For typed arrays, use ClassName[]

### Constructors

- __construct should be used instead of PHP4 style constructors.

## PHP General Notes

### Types

- true, false, and null MUST be lowercase.
- All other PHP types, keywords, and values SHOULD be used lowercase.
- DO NOT change the type of an existing variable (do not typecast).
- If you are going to return various different variable types from a method, you MUST properly declare your @return as mixed.

### Strings

- Use double quotes.
- If a string contains double quotes, you can use single quotes to avoid extra escaping.
- When performing concatenation, do not add spaces around the concatenation (dot) operator.
- You may use variable substitution as long as it is optimally readable.

### Arrays

- You MAY use PHP 5.4 short array syntax.
- The existing codebase uses PHP's longer array syntax: array(), which is preferred.
-  DO NOT use negative numbers as array keys.

### Control Statements

- Control statement conditions MUST have single space before and after parenthesis.
- Operators inside of parenthesis SHOULD be separated by spaces.
- Opening curly brace MUST be on the same line as the control statement.
- Closing curly brace of a control statement block MUST be on a new line.
- Braces MUST be used even for single line statements.
- Avoid using else whenever it makes sense.

### Method Calls

- All parameters SHOULD be passed on the same line.
- If a method or class constructor has more than 5 parameters, you SHOULD create an class to contain such parameter values and pass that instead.
- Do not pass array declarations as a parameter.
- Method calls are not required to have a single space before and after the parenthesis.

### Anonymous function (lambda) declarations

- There MUST be one space between the function, use, and the function’s open parenthesis.
- You SHOULD NOT use lambda operations whenever possible.

## Documentation

- Code without documentation is NOT allowed.
- All classes MUST contained a “file-level” docblock at the top of each file and a “class-level” docblock immediately above each class.
- DO NOT use @return if a method does return nothing.
- DO NOT use @param if a method does not have parameters.
- For unit tests, @covers MUST be used.
- Interline alignment is NOT covered.
- Refer to phpDoc documentation for docblock syntax and docblock topics not covered.

## Unit Tests

- All unit tests MUST have a @covers in their docblock.
- Methods SHOULD be unit-testable.
- Unit tests MUST not connect to a data tore or a third-party endpoint.
- Unit tests MUST not test across repos.

## Additional Rules

- USE empty() wherever possible.
- Return early when conditions nesting starts to get cluttered.
- Always use static except when accessing constants, private static properties, or for recursion to call current implementation again.
- The default flag value for an object not to do something is FALSE, not NULL, ‘’, or []
- Directory and namespace names should use lower case, plural form for nouns which present objects and singular form for names representing functionality/features.

## Spacing and White Space
		
- All parentheses, brackets, and curly braces have a space between them and any contents held within.

```php
someFunction( "foo", function() {
    // Some code
} );
```

- Conditional blocks
	- Add a space after if keyword and after condition
```php
if ( foo == bar ) {
    baz = 3;
}
```
 - If empty, they do not contain whitespace

```php
someFunction();
```
## Indentation and line breaks
- Code blocks are indented with tabs having a width of 4 spaces.
- The IDE should be set up to print tabs that have a width of 4 spaces when pressing the TAB key.
- Never mix spaces and tabs.

### Indent...
- Statements within blocks.
- Statements within a function body.
- Statements within a switch body.
- Statements within a case body.
- Statements inside a closure.
- Chained method calls.

### Insert one blank line...

Between statements in a block
```php
  if ( !url ) {
      stuff();

      return null;
  }
```
Between 2 blocks of code on the same indentation level
```php
if ( !url ) {
    stuff();

    return null;
}

someFunction( "foo", function() {
    // Some code
} );	
```

### DO NOT insert blank lines...
- After the beginning of and before the ending of: 
	- function 
	- try
    - catch
    - finally
    - switch
    - if
    - else
    - case
    - do, and while blocks:
```php
  // Incorrect.
  if (condition ) {

      stuff();
      someOtherStuff();

  } else {

      anotherStuff();

  }

  // Correct.
  if ( condition ) {
      stuff();

      var foo = 3;

      someOtherStuff( foo );
  } else {
      anotherStuff();
  }

  someMoreStuff();
```

## Miscellaneous Best Practices

- Lines of code SHOULD be 120 characters or less.
- The body of a method SHOULD not exceed 100 lines. Ideally it SHOULD be not exceed 40 lines.
- If something is not covered by this document, assume that PSR-2 rule applies (or in the case of namespaces, PSR-0).
- You SHOULD not pass assignment statements to conditional statements.
- You SHOULD use Inversion of Control implementation techniques to improve the modularity of your code or at the very least SHOULD avoid having objects that create other objects that they rely on to do work.

### Take a gander at: http://www.phptherightway.com/
