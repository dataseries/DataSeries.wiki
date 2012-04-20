DataSeries' data model is conceptually very similar to that used by relational databases. Logically, a DataSeries file is composed of an ordered sequence of _records_, where each record is composed from a set of _fields_. Each field has a _field-type_ (e.g., integer, string, double, boolean) and a name. A DataSeries record is analogous to a row in a conventional relational database. We call the type of a row the _extent-type_ because an _extent_ contains a collection of rows with the same fields and field-types.

A dataseries file starts with a file header, is followed by a type extent, zero or more user-data extents, an index extent and a file trailer.  The figure below shows this organization. The extent-type and index extents are the same as the other extents in the file except that their names and extent-types are hard-coded in the library.

![DataSeries file format](figures/file-format.png)

When a file is read, first the header will be read, then the trailer, the index extent and the type extent.  The index is needed to locate individual extents by type, and the trailer is needed to locate the index extent since it's size will not be known at the time of writing. 

# File header

The header on a DataSeries file contains the DataSeries file version, and five check values to determine the encoding format for integers and doubles.  DataSeries files are always written out using the native formats of the system doing the writing. We did this to minimize byte-swapping overheads, as usually the architecture reading the files is the same as the architecture writing the files.  The library transparently does endianness conversions in the rare circumstances that this is not true, the [[dsrepack]] utility can perform explicit conversion.

The header consists of the following items:

    4 bytes ASCII 'DSv1'
    int32 0x12345678 -- host byte order  
    int64 0x123456789ABCDEF0 -- host byte order
    double 3.1415926535897932384 -- host byte order
    double +inf -- host byte order
    double NaN -- host byte order

# Extents

An extent in a file consists of a header, the compressed fixed-sized fields, and then the compressed variable-sized fields.  The type of the extent must be one of the specially defined types, or one of the ones defined in the type extent.

An extent header comprises the following fields with the int32 values stored in host byte order:

    int32: compressed fixed-data size in bytes
    int32: compressed variable-data size in bytes
    int32: number of records records
    int32: uncompressed variable-size data in bytes
    int32: compressed adler32 digest
    int32: partly-unpacked bjhash digest
    byte: fixed-records compression algorithm (e.g. gzip, bzip) see ExtentType.hpp for specific defined values.
    byte: variable-records compression algorithm
    byte: extent type name length
    byte: 0 (padding)
    _type name length_ bytes: extent type name

The extent header is followed by the following data:

    zero pad to 4 byte alignment
    _compressed fixed-data size_ bytes fixed data
    zero pad to 4 byte alignment
    _compressed variable-data size_ variable data
    zero pad to 4 byte alignment

# In-memory extent format

After decompression, an extent has two pieces, the fixed piece and the variable piece.  The fixed piece has the fixed sized fields and fixed-sized offsets into the variable piece for variable data. The fields are sorted by size, and padding is added (if necessary) to make sure that each of the fields are aligned to their size.  This format allows for very efficient access to a field (a single addition + dereference) and allows for efficient interpretation of the data.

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
    int32: of compressed index extent size
    int32: bitwise complement (\~) of the previous field.
    int32: semi-random bytes -- used to be truely random, now is chained checksum of all extents
    int64: offset of the start of the index-extent in bytes.
    int32: bob jenkins hash of above values.
