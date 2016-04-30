`[GID, CHK1, CHK2, ...] = GID( { key1=value1, ..., key_n=value_n, ...}, { chk_key1=chk_value1, ... } )`

Algorithm:
=======================

### GID:

1. Sort keys in alpha order (`GID(John, Doe) = GID(Doe, John)`)
2. Catenate values
3. SHA256 hash
4. Convert to base32
5. Return prefix

### CHK:

1. SHA256 each key
2. Convert to base32
3. Return each prefix

Failure modes:
======================

[Polysemy](https://en.wikipedia.org/wiki/Polysemy):
----------------------

Ambiguity in meaning.  Single GID is assigned to multiple _different_ records.

### Condition (Collision)
`GID( John Doe, 1970 ) = GID( Jane Door, 1950 )`

### Detection & Mitigation

Adding an alternate hash as an additional check-key would detect this.  If `sha(ABC)=sha(DEF)`, `sha(ABC), md5(ABC) != sha(DEF), md5(ABC)`.  However, would be accomplish the same thing to just return a longer prefix (or the entire hash) if this every happens.  The point of using only a prefix is that we are assuming this _won't_ ever happen.


[Synonymy](https://en.wikipedia.org/wiki/Synonym_ring):
----------------------

Ambiguity in name.  Multiple different GIDs are assigned to the _same_ record.

### Condition
`GID( John Doe, 1970 ) != GID( Jonathan Doe, 1970 ) != GID( John Doe, 1970-01-01 )`

### Detection & Mitigation

This seems much more likely to happen, because it is an operator error.  The same patient may have multiple different aliases in the records, even if the unique ID for that patient is the same in the record system.

Solution:  When available, accept a known unique record (SSN, MRN) and associate that hash with the GID.  Each GID can be followed by the prefix of the hash of one or more check-keys.

```
GID( John Doe, 1970 ) = GID( John Doe, 1970, 123-45-6789, ABC ) = GID( Jonathan Doe, 1970, 123-45-6789)
            ABC       =                     ABC-XYZ-123         =                    DEF-XYZ
```

Then a secondary function can identify the preferred GID for a check-key given a reference database.

`PGID( DEF-XYZ, ref ) = ABC`

This would be stored in a central reference database formatted as a semantic ring definition:

```yaml
ABC: 
  aliases: [DEF]
  check-keys: [XYZ, 123]
...
```

