[[(back to user guide)|Dataseries user guide]]

There are a number of existing programs present in DataSeries that can be useful in working with DataSeries files.  We describe when one of these programs would be used, and sketch the general usage of each program here.  Detailed usage information on a program can be found on that programs manual page.  This page describes the general purpose programs, i.e. ones that work on files with any type.  There are also [[programs that work on specific types|DataSeries type specific analysis]].

Usually when you download DataSeries files from a remote repository, the files will have been compressed with [[bz2|http://www.bzip.org/]] compression. This compression is done so that the files will be a small as possible during transfer. However, bz2 is slow to decompress, and so it is useful to convert the downloaded files to a faster decompression algorithm, and sacrifice increased local storage space space.  The [[dsrepack]] program will perform this conversion.

The next most common operation is to take a quick look at the downloaded DataSeries files.  The [[ds2txt]] program will take a DataSeries file and convert it to text so that the type descriptions for the data stored in the file can be seen, and so that a few of the sample lines can be examined.

A better understading of the data in the file may be gained by looking at some statistics in the downloaded files.  This analysis can be done by using the [[dsstatgroupby]] program to calculate statistics over various combinations of columns grouped by another column.  This program can be looked at as a very restrictive version of the SQL select statement.

Finally, before running a large number of analysis programs over the downloaded files, it is usually useful to build an index over the downloaded files.  This step can be performed by running [[dsextentindex]].  This program generates an index which can efficiently return the [[extents|DataSeries file format#extents]] (sub-file chunks) that contain some amount of the desired data for the analysis.
