# Introduction #
A system that allows you to manage pages, news and pictures of your website. All you have to do is the HTML template, and of course you have to write your own text !

## What's up ? ##
The 1.x will be soon upgraded to 2.0, the backward compatibility will be there, but only for transition purposes. All compatibility code will be out as soon as 2.x becomes stable.

### What's new in 2.x ? ###
  * The code will now be object oriented and using new PHP components (such as PDO)
  * config.php will be out to an hybrid config system (XML for database config, other config items will be stored in the database)
  * New caching system that will boost up the entire site
  * URL Rewriting will be default, but I still have to code compatibility code for hosts that don't allow it.

### Coding status ###
Some classes are now coded and ready to use, basic functionality is running fine and smooth, but it's still using compatibility mode.
You can check updates in the updates tab, and latest sources are in SVN under branches/working (be careful, this is NO stable nor beta version !)