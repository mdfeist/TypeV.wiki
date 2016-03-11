Welcome to the CMPUT664_Project wiki!

# Motivation

 - expertise => Bug triage is hand-wavy motivation (Ali's paper).
 - are ASTs useful?
 - statistical power argument; use last 16 projects; confidence intervals --> skewed events
 - **Compare type coverage against file coverage** => Are ASTs worthwhile: do you need ASTs to do this?
 - Type DNA per author
 - Ignore `java.*` packages
 - Libraries that the project uses.

## Who is working on what? Who are the experts?

Take project, figure out {creation,use,modification} of classes, output
UML diagram.

 - Deletion of a class
 - Invocation of a class -- declare variables and field declarations.
                         -- parameter lists and return types
 - Care about revision number.

 - Use case:
    - Are things going according to plan

 - Over a timescale
 - Blah % of authors USE this.
 - Heatmap over time -- hot and cold.
    - Transitive, non-transitive
    - Click --> Almost no text

 - GitHub metrics are too coarse.

 - Authors + Classes.

## Goal

Make UML of who is doing what over time.

 - "Who is modifying this? Who created this? Who are the experts?"

### Worry about only this:

 - Use => new Foo(); Foo.x
 - Creation => class Foo{}

## Optional

 - Foo thing = FooFactory.makeFoo();
 - useFoo(FooFactory.makeFoo());

 - Addition => created class
 - Modification => Needs to know internals of projects.

 - In UML: Grey-out classes that no longer exist:
    - Insight into the history of the project.

 - ~~GraphViz/DOT...~~
    - research generation from UML
    - SVG CSS UML stuff.

 - Make a tool for visualizing authors.

 - Clone, run the tool, talk about types!

 - What is my team working on? What has my team been working on?
    - Who are the bug fixers?

 - Classes with list of people underneath
    -  Put list of people instead.

 - Make explicit:
    - use or modification
    - tangible coding reflected in the AST.
    - What sections are they touching?

 - Proportion that depend on this.
 - Transitive dependencies.
