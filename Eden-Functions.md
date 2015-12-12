A library of useful functions is provided for Eden, many of which have been ported over from the older tkeden tool. However, not all functions in tkeden are available here (yet) and there are many which are specific to this javascript implementation. This page documents all core functions, some plugins such as Canvas provide many more functions and these are documented on the relevant plugin wiki page.

### lib
* [eager()](#eager) - Flip autocalc to process changes
* [time()](#time) - Get current time in seconds since epoc
* [writeln(msg)](#writeln) - Print console output
* [apply(...)](#apply)
* [forget(symbol)](#forget) - Delete observable, func or proc
* [forgetAll(...)](#forgetAll) - Delete groups of observables
* [error(msg)](#error) - Display an error message
* [nameof(symbol)](#nameOf) - Get name from symbol pointer or object
* [todo(code)](#todo) - Execute code but do it later
* [touch(...)](#touch) - Expire symbol pointer(s)
* [doDefault(value, default)](#doDefault) - If value is undefined, return default
* [include2(url)](#include2) - Include a file using new parser *DEPRECATED*
* [execute2(code)](#execute2) - Execute a string as js-eden script using new parser
* [agentFromFile(name, file, execute)](#agentFromFile)

### lib/core
* [Object()](#Object) - Make an empty dictionary object
* [Point(x,y)](#Point) - Make a Point object
* [createView(name, type)](#createview) - Construct a new dialog view
* [showView(name)](#showView) - Make a hidden view visible
* [hideView(name)](#hideView)
* [highlightView(name)](#highlightView)
* [stopHighlightView(name)](#stopHighlightView)
* [destroyView(name)](#destroyView)
* [moveView(name, x, y)](#moveview) - Change position of view dialog
* [resizeView(name, width, height)](#resizeview) - Change size of view dialog
* [showObservables(...)](#showObservables) - Display an observable list view with specific configuration

### lib/math
* [roundDown(number, [precision])](#roundDown)
* [roundUp(number, [precision])](#roundUp)
* [roundMultiple(number, multiple)](#roundMultiple)
* [abs(number)](#abs) - Absolute value
* [acos(angle)](#acos) - Arc Cosine
* [asin(angle)](#asin) - Arc Sine
* [atan(angle)](#atan) - Arc Tan
* [ceil(number)](#ceil) - Ceiling
* [cos(angle)](#cos) - Cosine
* [exp(number)](#exp) - Exponent
* [floor(number)](#floor) - Floor
* [ln(number)](#ln) - Log
* [log(number, [base])](#log) - Logarithm
* [max(value, [...])](#max) - Get maximum value from arguments or list
* [min(value, [...])](#min) - Get minimum value from arguments or list
* [mod(x, n)](#mod) - Modulus
* [pow(power, value)](#pow) - Power
* [randomBoolean([probability])](#randomBoolean)
* [randomInteger(lower, upper)](#randomInteger)
* [randomFloat(lower, upper)](#randomFloat)
* [xorshiftRandomGenerator()](#xorshiftRandomGenerator)
* [random()](#random) - Random number
* [round(number, [precision])](#round) - Round
* [sin(angle)](#sin) - Sine
* [sqrt(number)](#sqrt) - Square Root
* [sum(...)](#sum) - Sum all arguments or a list
* [tan(angle)](#tan) - Tangent

### lib/clock
* [setedenclock(symptr, milliseconds)](#setedenclock)
* [removeedenclock(symptr)](#removeedenclock)

### lib/list
* [array(size, [initial])](#array) - Make a list of given size
* [positionInList(value, list, [lowerbound, issorted])](#positionInList)
* [reverse(list)](#reverse)
* [search(value, list, compare, [lowerbound, issorted])](#search)
* [sort(list, [function])](#sort)
* [sublist(list, from, to)](#sublist)
* [tail(list)](#tail)

### lib/type
* [char(value)](#char)
* [int(value)](#int)
* [charCode(value)](#charCode)
* [str(value)](#str)
* [type(value)](#type)
* [isBoolean(value)](#isBoolean)
* [isCallable(value)](#isCallable)
* [isChar(value)](#isChar)
* [isDefined(observable)](#isDefined)
* [isValue(value)](#isValue)
* [isFunc(value)](#isFunc)
* [isInt(value)](#isInt)
* [isList(value)](#isList)
* [isNaN(value)](#isNaN)
* [isNumber(value)](#isNumber)
* [isObject(value)](#isObject)
* [isPoint(value)](#isPoint)
* [isPointer(value)](#isPointer)
* [isProc(value)](#isProc)
* [isString(value)](#isString)

### lib/string
* [edenCode(string)](#edenCode)
* [concat(...)](#concat)
* [lowercase(string)](#lowercase)
* [RE(...)](#RE)
* [positionOfRE(...)](#positionOfRE)
* [escapeRE(string)](#escapeRE)
* [replaceFirst(source, search, replacement)](#replaceFirst)
* [substitute(...)](#substitute)
* [substr(string, from, [to])](#substr)
* [substringPosition(substr, target, [from])](#substringPosition)
* [trim(string)](#trim)
* [uppercase(string)](#uppercase)

### lib/dynamic
* [alias(newname, original)](#alias) - Allow an observable to be an alias for another
* [definitionOf(observable)](#definitionOf) - Get the definition as a string
* [definitionRHS(observable)](#definitionRHS) - Get definition expression
* [isDependent(obs1,obs2)](#isDependent)
* [isDependency(observable)](#isDependency)
* [patch(name, func)](#patch)
* [withAppendedItem(target, item)](#withAppendedItem)

### lib/functional
* [compose(func1,func2)](#compose)
* [foldl(func, initial, list)](#foldl)
* [foldr(func, initial, list)](#foldr)
* [List(...)](#list)
* [map(func, ...)](#map)
* [mapPartial(func, ...)](#map)
* [curry(func, ...)](#curry)
* [partApply(func, ...)](#partApply)
* [sequenceItoJ(low, high, ...)](#sequenceItoJ)
* [sequenceN(low, ...)](#sequenceN)
* [sequenceArithmetic(low, high, [...])](#sequenceArithmetic)
* [sequenceArithmeticN(low, ...)](#sequenceArithmeticN)
* [sequenceList(func, [...])](#sequenceList)
* [sequencePrevious(func, init, ...)](#sequencePrevious)


# <a id="abs"></a>abs(number)

* number - Any floating point or integer value

Returns the absolute value of the number, removing any negative sign.

# <a id="acos"></a>acos(number)

# <a id="asin"></a>asin(number)

# <a id="atan"></a>atan(number)

# <a id="ceil"></a>ceil(number)

* number - Any floating point value

Returns the number rounded up to the nearest integer.

# <a id="cos"></a>cos(number)

* number - Any floating point angle in degrees

Returns the cosine of the number.

# <a id="createview"></a>createView(name,type)

* name - A string name to give the view
* type - Type of view to create.

Constructs a dialog view of the specified type. The types of views available can be found in the menu bar and depends upon what plugins have been loaded.

# <a id="exp"></a>exp(number)

* number - Any floating point or integer value

Returns e to the power of number.

# <a id="execute"></a>execute(script)

* script - A string of Eden script.

Parses and executes the string as an Eden script.

# <a id="floor"></a>floor(number)

* number - Any floating point value

Returns the number rounded down to the nearest integer.

# <a id="forget"></a>forget(observable)

* observable - String of observable name.

Deletes the specified observable from the symbol table.

# <a id="hideview"></a>hideView(name)

* name - Name of the view dialog.

Hides the named view dialog. Can be shown again either using showView or using the menu bar.

# <a id="html"></a>html([name], html)

* [name] - Optional name of html view dialog, if more than one exists.
* html - A string of HTML code

Requires the HTML view plugin to be loaded. Will update the html content of a html view dialog.

# <a id="include"></a>include(file)

* file - File name of script.

Loads an Eden script file from the server. The file must be on the same server as js-eden. This is a blocking load so will be slow, see includeSSI for a non-blocking and faster loading mechanism.

# <a id="includecss"></a>include_css(file)

* file - File name of CSS code.

Loads CSS into the current session. The CSS file can be any URL, it is not restricted to the local server.

# <a id="includejs"></a>include_js(file)

* file - File name of Javascript code.

Loads Javascript into the current session. The JS file can be any URL.