# Statements
Note that in the latest versions of JS Eden, where a hand-crafted parser is being deployed, only one statement can be placed on the same line.
## Modifying Observables
* observable **=** expression;
* observable **+=** expression;
* observable **-=** expression;
* observable **/=** expression;
* observable **\*=** expression;
* observable **++**;
* observable **--**;

## Dependency Definitions
* observable **is** expression;

## Triggered Actions
* **proc** name : triggers { statements }
Triggers are a list of observable names separated by commas. The name for the proc must be a valid observable name.
