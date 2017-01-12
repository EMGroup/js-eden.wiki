# Using the Search

The title bar search box, you can find all sorts of things about a model, the environment and other scripts or models that people have made. It is also possible to search through other peoples scripts to find examples to use in your own project. The syntax for searching is similar to CSS selectors, if you are familiar with these.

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
