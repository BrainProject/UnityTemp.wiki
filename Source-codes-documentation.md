### You should write comments in your codes. 
You really should...

### Why use some syntax of comments
Any comments are better than no comments. But, if your comments will be formatted, it will be even better. It will be indexed by intelisense, searchable, etc. Mainly, we can use tools like [Doxygen](http://www.stack.nl/~dimitri/doxygen/), to create documentation of whole project, which is great help (not only) to new developers.

There is already prepared doxygen configuration file, so if you want latest version of documentation, run doxygen, use configuration file stored in "Documentation" folder of repository and you have it in a minute. Later, will can publish documentation somewhere online and add some magic into project to generate new 'build' of documenation each night.

### Syntaxes

You can combine more syntaxes if you like. We recommend C# one, as it has direct support from Visual Studio...

#### C##
You can use C# syntax, like:

`   /// <summary>`

`   /// Method for finding largest prime.`

`    /// </summary>`

`    /// <remarks>`

`    /// It will probably take some time`

`    /// </remark>`

`    /// <returns> The largest prime</returns>`

`    long int findLargestPrime()`


See e.g. [C# and XML Source Code Documentation](http://www.codeproject.com/Articles/11082/C-and-XML-Source-Code-Documentation) article for more details.

#### Javadoc
You can also use Javadoc syntax... see: [Javadoc](http://en.wikipedia.org/wiki/Javadoc)
