# Code structure

The code is divided in various namespaces, meant to reflect self-contained modules. Inter-dependence is sometimes needed, but I strived to maintain a sensible chain of dependency.

## Modules

The code is structured in a way that should make it easier, in the medium term, to split it into two or more modules. I can foresee at least the division between "model" and "application".

### The Model
The "model" module will contain all definitions and logic for characters and the systems around them (charms, equipment, etc). Classes are written following OOP standards: this means that, for instance, calling a `character.rest()` method will restore its Willpower and reset its stress as well in an atomic way. The model also encapsulates the serialisation / deserialisation procedures, which are achieved with JSON files. The models are meant to be app-independent, so that each UI will be able to implement persistence and interaction in its own way. The Model classes were written in pure C++11 to avoid dependency on Qt-specific code and achieve reusability.

### The Applications
The "application" module will contain the Qt UI and all dependencies needed to run it. It will roughly match the `qt` namespace.

Another "application" is the test driver in the `qt-test` project. There are no Qt-specific dependencies there, save the project build itself.

## Coding standard

I'm using a `snake_case` writing standard for classes and methods. This coding standard, meant to be used for the "model" module only, crept to the Qt side of coding as well, resulting in an unpleasant mix of snake_case and camelCase. I'm sorry about that.