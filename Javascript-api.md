Basics of the Javascript environment behind the js-eden interface.

* Accessing Symbols
* Scripts - Execution and Loading
* Loading and Configuring Plugins

# Accessing Symbols
Observables, functions and procedures are represented as JavaScript objects that are stored in a symbol table. The symbol table can be found at `root.symbols`. To access a specific symbol you need to give its name: `root.symbols["_status"]`.

## Getting the value of an observable
`root.symbols["_status"].value()` returns the current value of the observable. Do not directly used the internal `cached_value` property as that may not be up-to-date.

## Changing the value of an observable
`root.symbols["_status"].assign("New Status")` changes the value and will trigger any required dependency maintenance. Again, do not directly change `cached_value`.