Coding Standards: (HTML, JAVASCRIPT, jQuery, CSS, PHP)

# HTML Coding Standards
## Write valid HTML
All HTML code must be valid and well-formed. You must validate it against the HTML specification pertaining to the project you are working on. Unless another specification is requested or needed, use HTML5 Document Type Definition:

`<!DOCTYPE HTML>`

### Lowercase names
Element and attribute names must be in all lower case:

````
<!-- Correct --> 
<input name="name" type="text" /> 

<!-- Wrong -->
 <input name="name" TYPE="text" />
````


### Closing tags
Non-empty elements must have corresponding closing tags.
````
<h1>My title</h1>
<p>Some text</p>
````

Empty elements must be followed by a corresponding closing tag:

`<span></span>`

Elements with a single tag, such as HR, BR, INPUT, IMG must end with >:

````
<br>
<hr>
<img src="john.jpg" alt="John Doe" width="200" height="100">
````

Nested elements
Nested elements must be nested appropriately - for example:
``````
<!-- Correct -->
<div>
  <p>Some text</p>
</div>
``````
The <p> tag and its corresponding closing tag, `</p>` , are both nested inside the `<div>` and `</div>` tags. If elements overlap they are not properly nested. This is illustrated in the following code:

````
<!-- Wrong -->
<div>
  <p>Some text</div>
</p>
````

Attribute values
Attribute values, even numeric attributes should be quoted—for example:
````
<!-- Correct -->
<input name="age" type="text" size="3" />

<!-- Wrong -->
<input name=age type=text size=3 />
````
Indentation
Use soft tabs with 2 spaces for code indentation.

Use indentation consistently to enhance the readability of the code.

When elements carry over more than one line of code, indent the contents of elements between the start tag and the end tag. This will make it easy to see where the element begins and ends.

Example:
````
<div class="container">
  <header class="header">
    <h1>Site Name<span></span></h1>
  </header>
  <!-- / header -->
  <hr>
  <nav class="navigation">
    <ul>
      <li><a href="#">Link</a></li>
      <li><a href="#">Link</a></li>
      <li><a href="#">Link</a></li>
      <li><a href="#">Link</a></li>
      <li><a href="#">Link</a></li>
    </ul>
  </nav>
  <!-- / navigation -->
</div>
<!-- / container -->
````

Line endings
Format files with \n as the line ending (Unix line endings). Do not use \r\n (Windows line endings) or \r (Apple OS's).

Encoding and charset
Set encoding of HTML document and its charset to UTF-8 Normalization Form C (NFC):

`<meta charset="utf-8" />`

Special characters
Encode special characters, for example:

````
&amp;
&copy;
&raquo;
&gt;
````

HTML anchors
When you need to link to the section inside an HTML document use the ID attribute:
````
<a href="#section">link</a>
<div id="section"></div>
````
If it isn't possible to use IDs (for example because of the ASP.NET platform), use a named anchor:
````
<a href="#section">link</a>
<a name="section"></a>
````
Comments
Insert ending comment after closing tag of the HTML section in this format:
`<!-- / name-of-class-or-id -->`

Do not use starting comment.

Examples:

````
<ol class="accessibility-nav">
  <li><a href="#navigation">Skip to navigation</a></li>
  <li><a href="#content">Skip to content</a></li>
  <li><a href="#sidebar">Skip to sidebar</a></li>
</ol>
<!-- / accessibility-nav -->
 
<p>
  <a href="#" title="Go to homepage"><em>Home</em></a>
</p>
<!-- / breadcrumb -->
````

# Accessibility
Adhere to basic accessibility principles when writing HTML.

## General

Use h1 - h6 to identify headings
Use structural elements to group links.
Provide definitions for abbreviations by using the abbr and acronym elements.
Use language attributes on the HTML element to identify the default language of a document.

## Tables

Use table markup to present tabular information.
Use the scope attribute to associate header cells and data cells in data tables.
Use the summary attribute of the table element to give an overview of data tables.


## Forms
Provide submit buttons.
Use alt attributes on images used as submit buttons.
Use label elements to associate text labels with form controls.
Use the title attribute to identify form controls when the label element cannot be used.
Indicate required form controls.

## Images
Use alt attributes on img elements.
Use null alt text and no title attribute on img elements for images that Assistive Technology should ignore.



# JavaScript Coding Standards

## JavaScript Files
JavaScript programs should be stored in and delivered as .js files.

JavaScript code should not be embedded in HTML files unless the code is specific to a single session. Code in HTML adds significantly to page weight with no opportunity for mitigation by caching and compression.
`<script src=filename.js>`

## Indentation
The unit of indentation is four spaces. Use of tabs should be avoided because (as of this writing in the 21st Century) there still is not a standard for the placement of tab stops. The use of spaces can produce a larger file size, but the size is not significant over local networks, and the difference is eliminated by modification.

## Line Length
Avoid lines longer than 80 characters. When a statement will not fit on a single line, it may be necessary to break it. Place the break after an operator, ideally after a comma. A break after an operator decreases the likelihood that a copy-paste error will be masked by semicolon insertion. The next line should be indented 8 spaces.

## Comments
The comments should be well-written and clear, just like the code they are annotating. An occasional nugget of humor might be appreciated. Frustrations and resentments will not.

Example:
`i = 0; // Set i to zero.`

## Variable Declarations
All variables should be declared before used. JavaScript does not require this, but doing so makes the program easier to read and makes it easier to detect undeclared variables that may become implied globals. Implied global variables should never be used.

The var statements should be the first statements in the function body.

It is preferred that each variable be given its own line and comment. They should be listed in alphabetical order.
````
var currentEntry, // currently selected table entry
    level = 0,    // indentation level
    size;         // size of table
````

## Function Declarations

All functions should be declared before they are used. Inner functions should follow the var statement. This helps make it clear what variables are included in its scope.

There should be no space between the name of a function and the ( (left parenthesis) of its parameter list. There should be one space between the ) (right parenthesis) and the { (left curly brace) that begins the statement body. The body itself has indented four spaces. The } (right curly brace) is aligned with the line containing the beginning of the declaration of the function.

````
function outer(c, d) {
    var e = c * d;

    function inner(a, b) {
        return (e * a) + b;
    }

    return inner(0, 1);
}
````

## Names

Names should be formed from the 26 uppers and lower case letters (A .. Z, a .. z), the 10 digits (0 .. 9), and _ (underbar). Avoid the use of international characters because they may not read well or be understood everywhere. Do not use $ (dollar sign) or \ (backslash) in names.

Do not use _ (underbar) as the first character of a name. It is sometimes used to indicate privacy, but it does not actually provide privacy. If privacy is important, use the forms that provide private members. Avoid conventions that demonstrate a lack of competence.

Most variables and functions should start with a lower case letter.

Constructor functions that must be used with the new prefix should start with a capital letter. JavaScript issues neither a compile-time warning nor a run-time warning if a required new is omitted. Bad things can happen if new is not used, so the capitalization convention is the only defense we have.

## Statements
### Simple Statements
Each line should contain at most one statement. Put a ; (semicolon) at the end of every simple statement. 

### Compound Statements
Compound statements are statements that contain lists of statements enclosed in { } (curly braces).

### return Statement
A return statement with a value should not use ( ) (parentheses) around the value. The return value expression must start on the same line as the return keyword in order to avoid semicolon insertion.

### if Statement
The if class of statements should have the following form:
``````
if (condition) {
    statements
}

if (condition) {
    statements
} else {
    statements
}

if (condition) {
    statements
} else if (condition) {
    statements
} else {
    statements
}
``````
### for Statement
A the class of statements should have the following form:

````
for (initialization; condition; update) {
    statements
}

for (variable in object) {
    if (filter) {
        statements
    } 
}
````

## Whitespace
Blank lines improve readability by setting off sections of code that are logically related.

Blank spaces should be used in the following circumstances:

A keyword followed by ( (left parenthesis) should be separated by a space.

`while (true) {`

## {} and []
Use {} instead of new Object(). Use [] instead of new Array().

## Assignment Expressions
Avoid doing assignments in the condition part of if and while statements.

Is

`if (a = b) {`

a correct statement? Or was

`if (a == b) {`

## === and !== Operators.
It is almost always better to use the === and !== operators. The == and != operators do type coercion. In particular, do not use == to compare against falsy values.


# CSS coding standard
## CSS Files
CSS file includes must be done using <link> tags in the HTML/JSP files and NOT using @import in other css files.

````
#mainDiv {
   border: thin solid black;
   color: white;
   margin: auto;
}
````
## Selectors
Do not use CSS3 selectors. The selector(s) must be specified in separate lines.

````
.button-sort-ascending:hover,
.button-sort-none:hover {
   cursor: pointer;
}

````
## Naming Classes

Use all lowercase letters.
Separate words with hyphens (-) and no other separator.
We use 2 kinds of classes: Atomic and Component.

````
/* Component Class */
.comment-list
.sort-icon
/* Atomic Class */
.align-center
.border-gray
````
When adding classes to style elements in the page, follow the following steps:
Try and style the entire component using Bootstrap.
For any additional CSS, if the component is used in many places create a functional name for the class.
If the component does not have any recurring function, utilize the generic classes to achieve the styling.
Exception: If a particular element requires too many generic classes ( > 5) create a functional class name for it.

## Order of Attributes
Alphabetize the attributes, disregarding any browser prefix.
All browser-prefixed versions of an attribute must be written together.

````
.sort-icon {
   display: block;
   float: right;
   height: 17px;
   margin-top: 1px;
   width: 12px;
}
````
## Attribute Formatting

The semicolon after every attribute specification.

Space after the colon.

Drop the units for 0 values (eg: margin: 0).

All attribute(s) are to be specified in individual lines.

Attributes must have one more indentation than the selector.

# PHP - Coding Standard
### Indenting and Line Length − 

Use an indent of 4 spaces and don't use any tab because different computers use different settings for tabs. It is recommended to keep lines at approximately 75-85 characters long for better code readability.

### Control Structures −

These include if, for, while, switch, etc. Control statements should have one space between the control keyword and the opening parenthesis, to distinguish them from function calls. You are strongly encouraged to always use curly braces even in situations where they are technically optional.

Examples

````
if ((condition1) || (condition2)) {
   action1;
}elseif ((condition3) && (condition4)) {
   action2;
}else {
   default action;
}

````

## Function Calls 

Functions should be called with no spaces between the function name, the opening parenthesis, and the first parameter; spaces between commas and each parameter, and no space between the last parameter, the closing parenthesis, and the semicolon. Here's an example −

`$var = foo($bar, $baz, $quux);`

## Function Definitions −
Function declarations follow the "BSD/Allman style" −
````
function fooFunction($arg1, $arg2 = '') {
   if (condition) {
      statement;
   }
   return $val;
}
````

## Comments

C style comments (/* */) and standard C++ comments (//) are both fine. Use of Perl/shell style comments (#) is discouraged.

## PHP Code Tags

Always use <?php ?> to delimit PHP code, not the <? ?> shorthand. This is required for PHP compliance and is also the most portable way to include PHP code on differing operating systems and setups.

## Variable Names

Use all lower case letters

Use '_' as the word separator.

Global variables should be prepended with a 'g'.

Global constants should be all caps with '_' separators.

Static variables may be prepended with 's'.

## Make Functions Reentrant

Functions should not keep static variables that prevent a function from being reentrant.

## Alignment of Declaration Blocks

Block of declarations should be aligned.

## One Statement Per Line

There should be only one statement per line unless the statements are very closely related.

## Short Methods or Functions

Methods should limit themselves to a single page of code.

# jQuery coding Standards

Use a CDN to include jQuery on your page. 
````
<script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
<script>window.jQuery || document.write('<script src="js/jquery-2.1.4.min.js" type="text/javascript"><\/script>')</script>

<!-- the Second line is for backup of the first one -->

````
Not load multiple jQuery versions.

### jQuery Variables
Always cache jQuery selector returned objects in variables for reuse.

`jQuery("#id").css("color","green").attr("title,..); [chaining]`

### jQuery Selectors
Use ID selector
````
jQuery("#instruction div.another").css("background-color","grey");  // used querySelectorAll() method of JS
jQuery("#instruction").find("div.another").css("background-color","grey"); // getElementById(). the getelementbytagnames(). fast.
````

Don't Act on the Empty element.
````
var $mySelection = $("#nosuchthing");
  if ($mySelection.length) {
      $mySelection.slideUp();
  }
````

### Event Delegation
Attach the same event to multiple elements.

````

var list = $("#longlist");
  list.on("mouseenter", "li", function(){
    $(this).text("Click me!");
  });
  
  list.on("click", "li", function() {
    $(this).text("Why did you click me?!");
  });
````

Not use anonymous functions to attach events.
````
 function myLinkClickHandler(){...}
    $("#myLink").on("click", myLinkClickHandler);
````

### Use Object literals for parameters.
````
$myLink.attr({
    href: "#",
    title: "my link",
    rel: "external"
}); 
````