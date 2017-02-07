WatchmakerSuite (Java) is a reference implementation of all four Blind Watchmaker programs within a single unified and extensible framework, in the Java programming language.

The Java implementation is presently designed to satisfy these requirements:

<ul>
<li>Every feature of the original Blind Watchmaker programs should be available in WatchmakerSuite, including features that were left partially unimplemented in the original;</li>
<li>Workflow should follow the look and feel of the original Blind Watchmaker programs for Macintosh, so that the user can move with ease from using the original programs to using WatchmakerSuite and back again;</li>
<li>Translate core sections of the original Pascal code into Java in such a way that key algorithms may be
read side-by-side in a meaningful way;</li>
<li>Use no features of the Java language not available in the JDK 1.6 version of the language, to leverage
the number of installed Java virtual machines at the time of release;</li>
<li>The reference implementation will use Swing as the initial graphical user interface, but with a view towards making as much of the WatchmakerSuite API platform-neutral with respect to presentation layer (to speed the porting of WatchmakerSuite to other Java-driven platforms, such as Android);
<li>The reference implementation will use sound object-oriented design patterns which can be easily implemented in any modern object oriented programming language (to ease the translation of WatchmakerSuite into other implementation languages than Java.);</li>
<li>The framework must be easily extensible, so that new species of biomorph may be added easily. The interface between the program and specific species of biomorph must be as general as possible, so that implementation details of the new species are free to vary on the whim of the implementor of the new species.</li>
</ul>