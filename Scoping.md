In many languages, or extensions to those languages, there is some notion of object. An object is a grouping of state along with associated actions to modify or access that state. This can be done in a class-based way, where the structure and contents of an object are defined by blueprint. Or it can be done in a prototype-based way where each object is based upon some exemplar but is not restricted by it. So why do we need objects? And how can this be done in JS-Eden?

# Problems with Objects
Underneath JS-Eden is JavaScript which provides a prototype-based object mechanism, and it is possible to leverage this within JS-Eden to some degree. However, whilst prototype-based objects are relatively flexible, they are still not entirely suited to Empirical Modelling activities because of the following:

1. A classification needs to be made by the modeller, most likely at an early stage prior to fully understanding the problem.
2. Cross-cutting concerns. It may prove difficult or impossible to neatly split definitions as belonging to one object or another. Forcing such organisation may be inappropriate.
3. Complex hierarchies make observation more difficult not less.

The last point requires more explanation because it goes against the very reason for having objects in the first place, which is to reduce the incomprehensibility of a vast single flat view of state.

Organising state and action into a vast hierarchy of objects means that observation of that state is also restricted to observing objects and needing to know the path through the hierarchy to find what you are looking for. The arguments here are the same as those found in support of relational databases. It would be better if any view of the state could be supported rather than a single fixed view, as is possible using relational queries.

# Benefits of Objects
Despite the disadvantages given above, objects still have advantages and solve problems which (prior to scoping) the js-eden environment suffered from. Specifically:

1. Rapid creation of similar entities.
2. Shared and reusable code.
3. Conflicting names in a vast flat namespace of symbols.

These issues must be resolved to scale up, but the question is are there ways of doing so without backing ourselves into a corner with fixed ontologies?

# Scoping Scripts
A proposal, as implemented in the latest versions of JS-Eden, is to allow any existing script of definitions in the flat namespace to be scoped so that the context for the evaluation of those definitions is changed. This scoping is achieved by providing, temporarily, different definitions for some of the observables in the system and seeing what the consequences of that are on other observables that depend upon those changed.

In this way you can ask questions such as: what would the value of `a` be if I changed `b` to X?
