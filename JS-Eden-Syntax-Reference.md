# Statements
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
