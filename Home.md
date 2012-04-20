# Overview
DataSeries is a toolset for processing and analyzing large sets of tabular data.   It uses a data model similar to SQL. Data is grouped by types (ala SQL tables) that consist of a number of rows. Each row consists of a number of fields (a la SQL columns) of various types. DataSeries includes the C++ interface to quickly read and analyze DataSeries files. We have used it to store and analyze datasets containing more than 100 billion rows. The [DataSeries User Guide](DataSeries User Guide) describes how to use DataSeries.

A [brief article describing DataSeries](http://www.hpl.hp.com/techreports/2009/HPL-2009-323.pdf) was published in Operating Systems Review (January 2009, Vol 43, Issue 1). The [technical report](http://tesla.hpl.hp.com/opensource/DataSeries-tr-snapshot.pdf) that is part of the DataSeries distribution describes many of the experiments we have performed with DataSeries, and evaluations of various of its features.  

# Getting DataSeries
You have several options for getting DataSeries:

1. You can install DataSeries from [[the binary package releases|Installing from binary packages]].
1. You can build DataSeries from [[the tar file source releases|Building from source releases]].
1. You can build DataSeries from [[the current git repository|Building from version control]].

# Available data-sets
Some of the data that we have stored and analyzed is [available for public use](http://apotheca.hpl.hp.com/pub/datasets/).  The SNIA IOTTA working group also makes [data available in DataSeries](http://iotta.snia.org/traces/) and several other formats.  

# Detailed change information
The [DataSeries-NEWS.txt](http://tesla.hpl.hp.com/opensource/DataSeries-NEWS.txt) describes major changes to DataSeries.  There is also a ChangeLog file in the source tar files that is a dump of all the version control commit messages.  The [DataSeries-latest.tar.bz2](http://tesla.hpl.hp.com/opensource/sources/DataSeries-latest.tar.bz2) contains the latest release of DataSeries.  Previous versions can be found in [the sources directory](http://tesla.hpl.hp.com/opensource/sources/).

