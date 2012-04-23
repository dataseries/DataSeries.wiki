[[(back to user guide)|Dataseries user guide]]

DataSeries' data model is conceptually very similar to that used by relational databases. Logically, a DataSeries file is composed of an ordered sequence of _records_, where each record is composed from a set of _fields_. Each field has a _field-type_ (e.g., integer, string, double, boolean) and a name. A DataSeries record is analogous to a row in a conventional relational database. We call the type of a row the _extent-type_ because an _extent_ contains a collection of rows with the same fields and field-types.

A dataseries file starts with a file header, is followed by a type extent, zero or more user-data extents, an index extent and a file trailer.  The figure below shows this organization. The extent-type and index extents are the same as the other extents in the file except that their names and extent-types are hard-coded in the library.

![DataSeries file format](figures/file-format.png)

When a file is read, first the header will be read, then the trailer, the index extent and the type extent.  The index is needed to locate individual extents by type, and the trailer is needed to locate the index extent since it's size will not be known at the time of writing. 

# File header

The header on a DataSeries file contains the DataSeries file version, and five check values to determine the encoding format for integers and doubles.  DataSeries files are always written out using the native formats of the system doing the writing. We did this to minimize byte-swapping overheads, as usually the architecture reading the files is the same as the architecture writing the files.  The library transparently does endianness conversions in the rare circumstances that this is not true, the [[dsrepack]] utility can perform explicit conversion.

The header consists of the following items:

    4 bytes ASCII 'DSv1' 0x44,0x53,0x76,0x31 in hexadecimal
    int32 0x12345678 -- file byte order  
    int64 0x123456789ABCDEF0 -- file byte order
    double 3.1415926535897932384 -- file byte order, e.g 0x18 0x2d 0x44 x54 0xfb 0x21 0x09 0x40 in a little endian file
    double +inf -- file byte order, e.g. 0x7f 0xf0 0x00 0x00 0x00 0x00 0x00 0x00 in a big endian file 
    double NaN -- file byte order, any valid IEEE NaN value is ok.

# Extents

An extent in a file consists of a header, the compressed fixed-sized fields, and then the compressed variable-sized fields.  The type of the extent must be one of the specially defined types, or one of the ones defined in the type extent.

An extent header comprises the following fields with the int32 values stored in host byte order:

    int32: compressed fixed-data size in bytes
    int32: compressed variable-data size in bytes
    int32: number of records in the extent
    int32: uncompressed variable-size data in bytes, note that this will be 4 more than the decompressed size of the variable data because it includes the implicit 4 zero bytes that are always present.
    int32: compressed adler32 digest of the compressed data
    int32: partly-unpacked bjhash digest (see Extent.cpp for how this is calculated)
    byte: fixed-records compression algorithm (e.g. gzip, bzip) see below for currently defined values.
    byte: variable-records compression algorithm
    byte: extent type name length
    byte: 0 (padding so header is a multiple of 4 bytes)
    _type name length_ bytes: extent type name

The extent header is followed by the following data:

    zero pad to 4 byte alignment (0-3 bytes of 0x00)
    _compressed fixed-data size_ bytes fixed data
    zero pad to 4 byte alignment (0-3 bytes of 0x00)
    _compressed variable-data size_ variable data
    zero pad to 4 byte alignment (0-3 bytes of 0x00)

## Compression type identifiers

There are several compression algorithms possible for extents.  They are listed below.  If you attempt to read an extent with an unsupported compression algorithm, an error message will be generated.

* **none, id 0:** The extent is not compressed on data, the file representation is precicely the post-packing representation. 

* **lzo, id 1:** The extent is compressed using the [[lzo|http://www.oberhumer.com/opensource/lzo/]] compression algorithm.  Note this algorithm is the least likely to be supported because it is GPL, and because the dataseries implementation still uses liblzo1 which is obsolete. 

* **zlib, id 2:** The extent is compressed with the [[zlib|http://www.gzip.org/]] compression algorithm (similar to gzip, but without some header bits). 

* **bz2, id 3:** The extent is compressed with the [[bz2|http://www.bzip.org/]] compression algorithm.

* **lzf, id 4:** The extent is compressed with the [[lzf|http://www.goof.com/pcg/marc/liblzf.html]] compression algorithm. 


# In-memory extent format

After decompression, an extent has two pieces, the fixed piece and the variable piece.  The fixed piece has the fixed sized fields and fixed-sized offsets into the variable piece for variable data. The fields are sorted by size, and padding is added (if necessary) to make sure that each of the fields are aligned to their size.  Nullable fields will add a hidden boolean to the layout.  Note that the order of sorting is controlled by pack_field_ordering and the amount of padding is controlled by pack_pad_record.  This format allows for very efficient access to a field (a single addition + dereference) and allows for efficient interpretation of the data.

The algorithm starts by performing a stable sort on the list of fields in one of two orders.  If pack_field_ordering is set to small_to_big_sep_var32, or is not set, then the fields are sorted in the order (boolean, byte, int32, variable32, int64/double), i.e. int64s and doubles are considered identical for the purpose of the sort.  If pack_field_ordering is set to big_to_small_sep_var32, then the fields are sorted in the order (int64/double, int32, variable32, byte, boolean).

Next the fields a positioned contiguously in the order specified with padding added to align each field to start aligned with its size, e.g. variable32 aligned to a 4 byte boundary.  The bit fields are ordered from bit 0 to bit 7 within each byte, so the first 8 boolean fields will be in the first bit, and the next 8 boolean fields will be in the next byte.

# Pre-defined extent types

There are two hard-coded extent types (note they use spaces in their names, which works but has been found to be less convinient):

```
  <ExtentType name="DataSeries: XmlType">
    <field type="variable32" name="xmltype" />
  </ExtentType>

  <ExtentType name="DataSeries: ExtentIndex">
    <field type="int64" name="offset" />
    <field type="variable32" name="extenttype" />
  </ExtentType>
```

These types are interpreted in the same way as other types, see [[Defining types]] for more details.

# File trailer

A dataseries file ends with the trailer, which comprises the following fields:

    4 bytes: 0xFF 0xFF 0xFF 0xFF
    int32: size in bytes of the compressed index extent
    int32: bitwise complement (\~) of the previous field
    int32: semi-random bytes -- used to be truely random, now is chained checksum of all extents
    int64: offset of the start of the index-extent in bytes.
    int32: bob jenkins lookup-2 hash of above values.
