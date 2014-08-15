## Logger class
Purpose of Logger class is to simplify working with game log. 

### Usage
Logger is part of master game controller (see [MGC](https://github.com/BrainProject/UnityTemp/wiki/Master-Game-Controller) page for details). 

To add entry to log, simply call:

`MGC.Instance.logger.AddEntry("text of log-entry");` 

New line with time-stamp and your text will be added.

####Output format
For now, simple text file is used with simple structure - one line = one entry. Each entry can be arbitrary structured, e.g. via csv (comma separated values).

Broader discussion is needed about what and how should be logged.

####Further reading
Actually, it's possible to store information in any format or create our own according to our needs. Here is interesting article about [logging practices](http://dev.splunk.com/view/logging-best-practices/SP-CAAADP6). 
