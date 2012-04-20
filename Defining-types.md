An extent-type in DataSeries is similar to a SQL table create statement in that it defines the field-type of all the fields in a related group of records.  Every extent-type has a name that is intended to be a general description of the record.  We have found that using a naming convention that encodes type and hierarchical information, such as Trace::BlockIO::HPUX, Trace::NFS::common or Trace::NFS::read-write works well, providing information to the user on what is contained, and about extents that may be related (e.g., the Trace::NFS::* names above).  

Extent types are described in XML, which allows us to specify attributes associated both with the entire type, and with each individual field.  Some attributes are parsed and understood by the DataSeries library, while others are used by individual programs.  Since the type is written in XML, users can define additional conventions for their own use.

# Field types

The columns in an extent type are referred to as fields.  The following types are defined:

<table border="1">
<tr> <th>type</th> <th>description</th> </tr>
<tr> <td>bool</td> <td>Boolean -- true(1) or false(0)</td></tr>
<tr> <td>byte</td> <td>Byte -- unsigned: 0-255</td></tr>
<tr> <td>int32</td> <td>Signed 32 bit integer</td></tr>
<tr> <td>int64</td> <td>Signed 64 bit integer</td></tr>
<tr> <td>double</td> <td>IEEE 64 bit floating point</td></tr>
<tr> <td>variable32</td> <td>Sequence of up to 2^31 bytes</td></tr> 
<tr> <td>fixedwidth</td> <td>A fixed-width sequence of bytes.</td></tr>
</table>


# Field attributes

In addition to the field type, a field may have some attributes.  These attributes primarily affect
they definition of the field (opt_) or affect the way the field is transformed before compression
(pack_).  Other attributes may be specified to control sub-properties.  Known attributes include:

<table border="1">
<tr> <th>attribute</th> <th>description</th> </tr>

<tr> <td>opt_nullable</td> <td>Determines whether a field may be null in addition to the values for it's type.</td> </tr>

<tr> <td>pack_relative</td> <td>Delta-encoding compared to the same field in the previous row, or another field on the same row (for byte, int32, int64, and double)</td> </tr>

<tr> <td>pack_unique</td> <td>Field should be stored only once (for variable32 only)</td> </tr>

<tr> <td>pack_scale</td> <td>Precision of doubles (for double only)</td> </tr>

<tr> <td>comment</td> <td>Just a text comment for this field (stored only once in the type extent). While this attribute technically fits with all the "arbitrary" ones, it has become somewhat of a convention.</td> </tr>

<tr> <td>...</td> <td>You can put any other XML attributes in provided they don't start with pack or opt, they will just be ignored by the library.</td> </tr>
</table>


# Type attributes

Some of the dataseries properties apply to the entire extent type.  In this case, they are specified as attributes on the ExtentType element.

<table border="1">
<tr> <th>attribute</th> <th>description</th> </tr>

<tr> <td>namespace</td> <td>Used to make names in a type unique.  Should be a domain name that the creator of the type controls.</td> </tr>

<tr> <td>version</td> <td>Version number for the type in the form major.minor with the semantics that minor versions are only allowed to add new fields, whereas major versions can remove fields, rename fields or change field semantics.  This means that analysis code that can process version 1.x will work on any version 1.y for y >= x, but may or may not work on version 2.0.</td> </tr>

<tr> <td>pack_null_compact</td> <td>Should we remove all of the nullable fields before running the results through compression.  For records with many nullable values this can greatly increase the compression ratio at a cost of additional computation time.  The technical report evaluates this option in the section on the Ellard Traces.</td> </tr>

<tr> <td>pack_pad_record</td> <td>This option controls how the record is padded.  Originally all records were padded to 8 bytes.  For records with only 4 byte or smaller fields, this wastes some amount of space, and hence the option to pad to the maximum column size was added.  The technical report evaluates this option in the section on the 1998 World Cup traces.</td> </tr>

<tr> <td>pack_field_ordering</td> <td>This option controls how the fields are ordered within a record.  It turns out some files compress better with different field orderings.  The technical report evaluates this option in the section on the 1998 World Cup traces.</td> </tr>

</table>

