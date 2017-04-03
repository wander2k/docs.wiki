# General JS Formatting Styles and Guidelines

## Naming Conventions
- All Function names and variables are to be camelCased
- Prototypical objects should be named with UpperCamelCase
- Module names (for named path references) are to be named all lowercase

## Spacing and White Space
		
- All parentheses, brackets, and curly braces have a space between them and any contents held within.

```javascript
someFunction( "foo", function() {
    // Some code
} );
```

- Conditional blocks
	- Add a space after if keyword and after condition
```javascript
if ( foo == bar ) {
    baz = 3;
}
```
 - If empty, they do not contain whitespace

```javascript
someFunction();
```
## Indentation and line breaks
- Code blocks are indented with 1 tab.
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
```javascript
  if ( !url ) {
      stuff();

      return null;
  }
```
Between 2 blocks of code on the same indentation level
```javascript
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
```javascript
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

## Commenting
- Be generous with comments
- It is useful to leave information that will be read at a later time by people (possibly yourself) who will need to understand what you have done. 
- The comments should be well-written and clear, just like the code they are annotating. 

- It is important that comments be kept up-to-date. 
- Erroneous comments can make programs even harder to read and understand.

- Make comments meaningful. 
- Focus on what is not immediately visible. 
		
- Generally use line comments. 

- Line comments (slashes) are followed by a space, then the comment

```javascript
// Some Comment
```
### Comment blocks follow this convention (but again, generally use line comments)
```javascript
/**
 * functionFoo attempts to do this and then do that
 *
 * @param {string} key 			The string to return the value for
 * @param {boolean} parse 		Whether to JSON.parse the returned value
 *                          	NOTE: Default is true
 *
 * @return {mixed} 				If a value is found, returns it
 *                        		Otherwise returns null
 */
```

