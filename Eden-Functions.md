A library of useful functions is provided for Eden, many of which have been ported over from the older tkeden tool. However, not all functions in tkeden are available here (yet) and there are many which are specific to this javascript implementation. This page documents all available functions.

* [abs](#abs) - Absolute value
* acos - Arc Cosine
* asin - Arc Sine
* atan - Arc Tan
* ceil - Ceiling
* cos - Cosine
* createView - Construct a new dialog view
* exp - Exponent
* execute - Execute a string of Eden script
* floor - Floor
* forget - Delete an observable
* hideView - Hide a dialog
* html - Generate HTML output in a dialog
* include - Include another Eden script file
* include_css - Include CSS file
* include_js - Include Javascript file
* includeSSI - Use server-side include of Eden scripts
* int - Convert string to int
* log - Logarithm
* moveView - Change position of view dialog
* pow - Power
* rand - Random number
* random - Random number (?)
* require - Specify a required plugin
* resizeView - Change size of view dialog
* round - Round
* sin - Sine
* sqrt - Square Root
* str - Convert to string
* tan - Tangent
* time - Get current time
* writeln - Output status and console log

# <a id="abs"></a>abs(number)
* number - Any floating point or integer value
Returns the absolute value of the number, removing any negative sign.

# <a id="acos"></a>acos(number)