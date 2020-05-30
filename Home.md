# History
The Exasol database collects numerous statistics by default.
However over the past years I created quite some scripts (mainly in python) to gather additional statistics on our Exasol installation and visualize this data in an ever growing django application we wrote.

As I'm not allowed to share these script (or the django application) I began to rewrite these collector scripts in form of in database lua scripts.

I have to thank @wildraid for his idea to the index_access statistics.

For a quick start have a look at [[Getting started]]
