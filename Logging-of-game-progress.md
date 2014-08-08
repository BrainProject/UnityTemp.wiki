#### Logger class
There is static `Logger` class accessible from every other script. To add new entry you can simply call: `Logger.addLogEntry("this is my entry");` to add new entry to log file.

####How it works
`Logger ` should be initialized automatically in 'main' scene via ''Logger'' prefab with 'Don't destroy' property. This way, `Logger ` class is always initialized only once. If you want to debug single scene (e.g. "myGreatGame.scene") without ''going through'' main scene, simply add instance of "Logger" prefab to your scene hierarchy. 

''Logger'' prefab has two variables of `Logger ` - `path` and `filename`.

####Output format
For now, simple text file is used with simple structure - one line = one entry. Each entry can be arbitrary structured, e.g. via csv (comma separated values).
Broader discussion is needed about what and how should be logged.

####Further reading
Actually, it's possible to store information in any format or create our own according to our needs. Here is interesting article about [logging practices](http://dev.splunk.com/view/logging-best-practices/SP-CAAADP6). In conclusion, it depends only on our agreement and future needs.
