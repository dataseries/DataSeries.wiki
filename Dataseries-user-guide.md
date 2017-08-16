The DataSeries user guide explains how to [[use existing programs|DataSeries general-purpose programs]], [[run existing analysis|DataSeries type-specific analysis]], [[define types|Defining types]], [[create new analysis|Create new analysis]], [[re-use existing modules|DataSeries modules]], [[create conversion programs|Writing conversion programs]].  It is intended to cover all of the information that a user would need in order to use DataSeries.  If you want to learn about experiments that have been performed to evaluate DataSeries, you can look at the [technical report](https://github.com/dataseries/DataSeries/blob/master/doc/tr/dataseries-tr.pdf).

DataSeries is a trace file format and manipulation library.  It is intended for storing structured serial data, so it is similar to a append only [[SQL database|http://en.wikipedia.org/wiki/SQL]] in that it stores data organized into the equivalent of tables.  It is different in that the rows of the tables have an order that is preserved.  It is also different in that DataSeries does not at this point have a query language interface.  To access DataSeries data, the programmer will need to write a module to process the data, and compile and link that module in to a program.  Dataseries also explicitly exposes the underlying storage of the data in files, although this can be partially hidden through the use of DataSeries indices.

**Note:** This document is woefully incomplete.  Patches to improve it are greatly appreciated.  Alternately, create an account on github and send mail to lintel-users (at) lists.sourceforge.net to get direct access to the wiki.

Common tasks:

1. [[Use an existing general-purpose program on existing data files|DataSeries general-purpose programs]]
1. [[Run an existing type-specific analysis on matching data files|DataSeries type-specific analysis]]
1. [[Create a new analysis on existing data files|Create new analysis]]
1. [[Re-use existing modules in a new program|DataSeries modules]]
1. [[Convert some raw data into DataSeries|Writing conversion programs]] -- the same techniques will let you write directly into DataSeries
1. [[Understand the on-disk file-format|DataSeries file format]]
