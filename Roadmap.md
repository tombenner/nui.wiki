[@Stunner](https://github.com/Stunner) and I ([@timbodeit](https://github.com/timbodeit)) were recently added as maintainers to the NUI project.
We're working towards shipping a 0.6.0 release, that will offer [renderer customization](https://github.com/tombenner/nui/issues/317), bring support for frameworks and native imports in Swift.
Once this version is released, we'll work through the remaining pull requests.

If you want to contribute, here are some things you could do:

* Help improve the [Test Suite](https://github.com/tombenner/nui/issues/48)  
  [@squarefrog](https://github.com/squarefrog) has done great work in covering a large part of nui supported classes with unit tests. A few classes are still not covered though. Have a look at the [issue](https://github.com/tombenner/nui/issues/48) for details.
* Pick one of the [open issues](https://github.com/tombenner/nui/issues)  
  If we encounter an issue that seem easy / not too time consuming to solve, we'll add a [d1:easy](https://github.com/tombenner/nui/labels/d1%3Aeasy) tag.
  Looking through these issues first might be a good place to start, if it is your first time contributing to the NUI library.
* Finish [#223](https://github.com/tombenner/nui/issues/223) UIView tintColor  
  [@ScottFerwerda](https://github.com/ScottFerwerda) has come quite far with this in [#298](https://github.com/tombenner/nui/pull/298), but his pull request still needs some work. Have a look at the comments in the [pull request](https://github.com/tombenner/nui/pull/298).

Below are a number of major features we'd like to add. Please see the discussion of each feature in its issue. Contributors are always very welcome!

* [Specify Inheritance in Stylesheet](https://github.com/tombenner/nui/issues/75) - Would allow inheritance rules to be specified within the stylesheet.
* [Dedicated Graphics Engine](https://github.com/tombenner/nui/issues/34) - Support graphics that don't rely on UIKit's limited methods
* [Pseudo-classes](https://github.com/tombenner/nui/issues/39) - Support for pseudo-classes (e.g. `Button:highlighted`)
* [OS X Support](https://github.com/tombenner/nui/issues/7) - NUI for OS X UI elements
* [Descendant Selectors](https://github.com/tombenner/nui/issues/86) - Consult issue [#86](https://github.com/tombenner/nui/issues/86) for more context.