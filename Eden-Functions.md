A library of useful functions is provided for Eden, many of which have been ported over from the older tkeden tool. However, not all functions in tkeden are available here (yet) and there are many which are specific to this javascript implementation. This page documents all core functions, some plugins such as Canvas provide many more functions and these are documented on the relevant plugin wiki page.

* [abs](#abs) - Absolute value
* [acos](#acos) - Arc Cosine
* [asin](#asin) - Arc Sine
* [atan](#atan) - Arc Tan
* [ceil](#ceil) - Ceiling
* [cos](#cos) - Cosine
* [createView](#createview) - Construct a new dialog view
* [exp](#exp) - Exponent
* [execute](#execute) - Execute a string of Eden script
* [floor](#floor) - Floor
* [forget](#forget) - Delete an observable
* [hideView](#hideview) - Hide a dialog
* [html](#html) - Generate HTML output in a dialog
* [include](#include) - Include another Eden script file
* [include_css](#includecss) - Include CSS file
* [include_js](#includejs) - Include Javascript file
* [includeSSI](#includessi) - Use server-side include of Eden scripts
* [int](#int) - Convert string to int
* [log](#log) - Logarithm
* [moveView](#moveview) - Change position of view dialog
* [pow](#pow) - Power
* [rand](#rand) - Random number
* [random](#random) - Random number (?)
* [require](#require) - Specify a required plugin
* [resizeView](#resizeview) - Change size of view dialog
* [round](#round) - Round
* [sin](#sin) - Sine
* [sqrt](#sqrt) - Square Root
* [str](#str) - Convert to string
* [tan](#tan) - Tangent
* [time](#time) - Get current time
* [writeln](#writeln) - Output status and console log

# <a id="abs"></a>abs(number)

* number - Any floating point or integer value

Returns the absolute value of the number, removing any negative sign.

# <a id="acos"></a>acos(number)