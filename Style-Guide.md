# General

### Naming Format
**camelCase** should be applied to all instances that require naming, including files, variables, and functions.
```
mainPage.php
$numberOfStudents = 20;
getVote();
```
### PHP Tags
All opening tags should be accompanied by a closing tag; make sure that they are lined up as well. 

*Tip: If your editor does not do it automatically, always write out the closing tags. Also applies for braces or parenthesis*

### End of File (EOF)
Every file should contain one blank space and the very end to allow for easy expansion, if necessary
```
<?PHP
echo "Learn this style guide well!
?>
    //One extra line at EOF
```

###Comments



### Formatting
This section outline various, general formatting rules related to whitespace and text.

Line length MUST NOT exceed 80 characters, unless it is text
i.e. |---- 80+ chars ----| → refactor expression and/or break list values
Line indentation MUST be accomplished using tabs
i.e. function func() { ↵ ⇥ ... ↵ }
Blank lines SHOULD be added between logical blocks of code
i.e. ... ↵ ↵ ...
Text alignment MUST be accomplished using spaces
i.e. $var · · · = ...;
Trailing whitespace MUST NOT be present after statements or serial comma break or on blank lines
i.e. no ... · · ↵ · ↵ ...
Keywords MUST be all lowercase
e.g. false, true, null, etc.
Variables MUST be all lowercase and words MUST be separated by an underscore
e.g. $welcome_message
Global variables MUST be declared one variable per line and MUST be indented after the first
e.g. global $var1, ↵ ⇥ $var2;
Constants MUST be all uppercase and words MUST be separated by an underscore
e.g. WELCOME_MESSAGE
Statements MUST be placed on their own line and MUST end with a semicolon
e.g. welcome_message();
Operators MUST be surrounded by a space
e.g. $total = 15 + 7;, $var .= '';
Unary operators MUST be attached to their variable or integer
e.g. $index++, --$index
Concatenation period MUST be surrounded by a space
e.g. echo 'Read:' . $welcome_message;
Single quotes MUST be used
e.g. echo 'Hello, World!';
Double quotes SHOULD NOT be used
e.g. echo "Read: $welcome_message"; → echo 'Read: ' . $welcome_message;

## HTML

### Boilerplate code
Every HTML file should include this basic heading. if you are using VScode, you can type 'h' and click on html5 in the suggestions.
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
   
</body>
</html>
```

### `type` attributes (Google)

Omit type attributes for style sheets and scripts.

Do not use type attributes for style sheets (unless not using CSS) and scripts (unless not using JavaScript).

Specifying type attributes in these contexts is not necessary as HTML5 implies text/css and text/javascript as defaults. This can be safely done even for older browsers.

```html
<!-- Not recommended -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css"
    type="text/css">
<!-- Recommended -->
<link rel="stylesheet" href="https://www.google.com/css/maia.css">
```
### Formatting (Google)
Use a new line for every block, list, or table element, and indent every such child element.

Independent of the styling of an element (as CSS allows elements to assume a different role per display property), put every block, list, or table element on a new line.

Also, indent them if they are child elements of a block, list, or table element.

````html
<ul>
  <li>Moe
  <li>Larry
  <li>Curly
</ul>
`````

### Quotation Marks

When making class or id names for HTML elements, use double quotation marks("") instead of single quotes ('')

```html
<div class="container"></div>
```
## CSS/Bootstrap
Styles will mostly be managed through bootstrap. However, some vanilla CSS might be used.

### Block Declaration

Space between selector and block. The opening brace should be on the same line as the selector as well.

```css
#video {
  margin-top: 1em;
}
```

### Separate Block Declarations

Block declarations should be separated by one line of space.

```css
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```
### Bootstrap
Refer to bootstrap documentation: https://getbootstrap.com/docs/5.1/getting-started/introduction/


## Javascript

## PHP

## SQL
Root keywords should always be capitalized (SELECT, FROM, WHERE, AS, etc.)