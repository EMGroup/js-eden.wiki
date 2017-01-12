# Using the Search

With the title bar search box, you can find all sorts of things about a model, the environment and other scripts or models that people have made. It is also possible to search through other peoples scripts to find examples to use in your own project. The syntax for searching is similar to CSS selectors, if you are familiar with these.

Many other search boxes exist in the environment that also take the same search syntax, as does the `do` command.

## Selector Search
### Names
You can search for something by its name just by using its name directly. This will do an exact match:
````
myobservable
```

Or you can include a * to match anything and find all named things that fit a pattern:
```
my*
*observable
my*ble
```

For more advanced users, a regular expression can be used to match names:
```
/^my[abc]+$/
```

### Hash Tags
Observables, scripts and all kinds of statement can have an associated documentation comment that includes hashtags. Similarly, projects as a whole have hashtags and can also be searched for using them.
```
#library
#mytag
```

As with names, `*` can be used to match any partial tag.
```
#lib*
```

And a regular expression may also be used with hashtags.
```
#/^step[0-9]+/
```

### Attributes
Searchable statements, observables and projects all have various attributes that can be searched for, such as `type` which is the kind of statement or thing that it is. Attributes can be queried as follows:
```
.type(when)
.type(is)
#sometag.type(function)
.comment
```

Note that using `.comment` without any bracket parameter means "does it have this attribute", ie. only match statements that have a comment.

By default the comparison is equality if a parameter is given, but some attributes are numeric or can otherwise be compared in other ways such as with `<`, `>`, `<=`, `>=`, `!=` and `~=`. A few attributes such as `.depends` and `title` have a default of `~=` meaning "contains" rather than equals (this would be the same as `=*some string*` for `title`).
```
.date(<5/01/2017)
.lines(>1)
```

Most attributes also accept lists of values to check against:
```
.depends(x,y,z)
```

Available attributes are:
* `.name`  -  Same as directly searching by name except it can take a comma separated list of names to match.
* `.type`  -  The kind of statement: is, assign, when, func, proc, if, for, script and more. Can also be a list.
* `.id`  -  The exact and unique id string for a statement. Can be a list.
* `.datatype`  -  The expected return type of any expression: number, boolean, list, string, unknown.
* `.lines`  -  Number of lines.
* `.depends`  -  What this statement depends upon (uses in its expression). Can be a list of patterns.
* `.time`  -  Same a date, accepts some date/time string and an optional comparison type.
* `.date`  -  Same as time.
* `.title`  -  Some statements have a title, projects always do. This takes a string to match.
* `.author`  -  Projects and some statements have a known author, pattern match this.
* `.version`  -  Only works on projects directly.
* `.comment`  -  If the statement has a comment. If a parameter is given then it pattern matches against it.

### Pseudo Properties

Normal attributes are static and directly associated with a particular element. Pseudo properties however, are dynamic in nature and depend upon the context of the element. These properties are dynamic state or calculated attributes, but are otherwise similar to normal attributes with respect to parameters and comparisons, only the start with a `:` instead of a `.`.

* `:line`  -  Calculate its source line number relative to its direct parent node and compare.
* `:determines`  -  If the statement is active and determines a list of other statements.
* `:first`  -  If it is the first statement in a block. No parameter.
* `:last`  -  If it is the last statement in a block. No parameter.
* `:nth`  -  If it is the n-th statement in a block. Parameter is a number (starting at 1) and an optional comparison.
* `:unexecuted`  -  Matches statements that have not been executed yet. No parameter.
* `:executed`  -  Matches statements that have been executed. No parameter.
* `:active`  -  Matches statements that correspond or are identical to the current definition of an observable.
* `:value`  -  Calculates the statements resulting value and compares.
* `:root`  -  Match statements that have no parent. No parameter.
* `:project`  -  Match only the project script. No parameter.
* `:remote`  -  Match only remote statements, this excludes the project and everything in it. No parameter.
* `:matches`  -  Allows a list of additional selector queries to be tested.
* `:not`  -  Same as matches except it inverts the result, it must not match.
* `:age`  -  Relative age, the parameter can be `<5s`, `>5s`, `>5m`, `>5m 10s`, `<20days`, for example.

### Structure
Structural queries allow you to ask for all statements that are a child/parent/sibling of some other statement. This allows you to navigate nested script blocks, filtering your results based upon where they are in the structure.

Direct child of:
```
start > my*
```

The example above asks to find all statements with a name matching `my*` the are direct children of a (script) statement with the name matching `start`.

Indirect child of:
```
myscript >> #x
```

Using `>>` denotes indirect child of some other statement. In the above case, find statements with `#x` that are somewhere inside a statement called `myscript`. This explores deep into nested blocks of script.

Direct parent of:
```
floor* <
```

The above means return statements that are the direct parent of any statements with a name matching `floor*`. This is useful to find out what script(s) contain certain definitions or statements.

Indirect parent of:
```
car* << :root
```
Using `<<` returns all parents, direct or indirect. In the example, it returns all root scripts that contain some statement with a name matching `car*`. In practice this will result in a list of projects that define something to do with `car`.

# Old notes
# Searching for Things
Several views have text boxes where you can type in some characters to limit the display to showing fewer observables.  Some characters have special meanings when they are written inside a search box.  The meaning of the special characters depends on the value of the user preference option called "Simplified searching".

## Simplified Search Mode
In simplified search mode:
* A star (`*`) stands for zero or more missing characters.  The missing characters can be any characters.
* A question mark (`?`) stands for exactly one missing character.
* The word `or` can be used to search for two different things simultaneously, for example, `circle or ellipse`.

There are no other special characters available.

When a search term includes a star or a question mark then the observables must match the search term fully.  For example `E*s` will _not_ match `Ellipse` because `E*s` doesn't include anything that matches with the final _e_ character in `Ellipse`.  To find all observables whose names contain an _E_ and an _s_ you can add extra star characters, like `*E*s*`.

When the search term doesn't contain any stars or question marks then things are simplified further still.  In this case JS-EDEN will usually assume that you meant to put a star before and a star after what you have written.

### Origins
Star and `OR` are available on Google search, though Google requires that you write the word `OR` in capital letters whereas in JS-EDEN it does not matter.  Star and question mark are available in Microsoft Access and some other database products such as library catalogues.  Star and question mark are also used to search for files in Microsoft Windows and at the command prompt in Windows and Unix. See [Wikipedia](https://en.wikipedia.org/wiki/Wildcard_character) for further background information.

##Complicated Search Mode
Regular expression syntax is used when simplified searching is disabled.  This is a powerful search language involving many punctuation symbols that have special meanings.  Regular expressions are commonly found in programming languages and the Unix shell.  See the [Mozilla Developer Network article about regular expressions in JavaScript](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions) for a list of the available special characters.  Star and question mark are interpreted differently in regular expression mode.  For example, `ab*` means an _a_ followed by zero or more _bs_.  For a star or a question mark to match any character it is necessary to prefix it with a dot (which is also a special character).  For example, `ab.*` does match _ab_ followed by anything.  Like JS-EDEN, Unix also supports both simple wildcards and regular expressions.

Even when the simple search setting is enabled, if what you type something that isn't a valid a simple search expression then it will be interpreted as a regular expression instead.

##Case Sensitivity
Searches are performed case sensitively when one of the search terms includes a capital letter, otherwise they are case insensitive.
