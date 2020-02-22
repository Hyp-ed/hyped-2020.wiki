# Makefiles

This page explains the structure of our makefiles as well as the general Makefile syntax.

## Basic usage

* What are the basic configuration options? (`MAIN`, `NOLINT`, `VERBOSE`, `CROSS`,...)
* What are the most important targets
* How/when to use `-j` option. Are there any other useful flags?

## Common modifications

Where do we expect some modifications to be needed? ("If you want to do achieve X, do Y." kind of thing)

## Our structure

Where are all the makefiles? What are the different makefiles for?

## Makefile syntax

* Basic structure: targets, dependencies, recipes
* Indentation, tabs/spaces
* Variables: how do we declare and use them?
* Difference/relationship between `=`, `:=` and `+=`. Are there any other related symbols?
* What does it mean when there is nothing on the 
* What is `$@`, `$*` and `$<`? Are there any similar ones?
* There is something about percentage sign. E.g. `%.o` Is it some wildcard? Are there other wildcards?
* How does `include` work? Does it just "copy" over the contents of the included file or does it do something smarter?
* What does `define <...> endef` do?
* What's `.PHONY`?
* What are `shell`, `call`, `foreach`, `findstring`, `info`, `warning`, `patsubst` and `dir`?

