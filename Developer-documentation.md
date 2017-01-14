# Watchmaker Suite Developer Information

## Watchmaker Suite Pascal Sources (Second Edition)

(Main article: [[Watchmaker Pascal Source Second Edition]])

## Build environment

Watchmaker Suite is written in Java with source level compliance set to 1.6 ("Java 6"). The application has no library dependencies outside the Java standard API. 

This is the development stack used by the project maintainer. Being 100% pure Java, the application can be developed using any Java IDE that can handle Java 1.6 or later.

* [Java Development Kit (JDK)](http://java.oracle.com) (1.6 or later, currently using 1.8 in 1.6 source compatibility mode.)
* [Eclipse Neon.2](http://www.eclipse.org/)
* [EGit 4.6.0](http://www.eclipse.org/egit/) EGit (Git Integration for Eclipse)

## Architecture

Watchmaker Suite is written using the Java Swing library for its graphical user interface. From the developer perspective, there are two main tiers to the program, consisting of the WatchmakerSuite application itself, together with the Watchmaker Morph API for developers of new kinds of Biomorph.

### WatchmakerSuite Application

### Watchmaker Morph API

The Watchmaker Morph API defines Java classes and interfaces that are used to define specific kinds of Morph. The most important classes and interfaces are:


* Morph - a morph represents a particular individual biomorph creature
* Genome - An abstract data structure that can be customized to represent the collection of "genes" which make up the genome of the biomorph. Genomes are copied and then mutated to produce offspring genomes.
* Mutagen - A mutagen "visits" a genome in order to make changes to it.
* MorphConfig - A MorphConfig object represents a particular variety of morph, with methods to create new Morphs, and to obtain references to the Mutagen object which is responsible for mutating morph genomes.

## Morph Types

### Monochrome biomorphs
(Main article: [[Monochrome biomorphs]])

### Colour biomorphs
(Main article: [[Colour biomorphs]])

### Snails (aka Conchomorphs)
(Main article: [[Snails]])

### Arthromorphs
(Main article: [[Arthromorphs]])