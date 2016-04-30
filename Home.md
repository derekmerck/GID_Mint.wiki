Algorithm:
=======================

input= { key1=value1, ..., key_n=value_n }
output = Unique GID

1. sort keys in alpha order
2. Catenate values
3. SHA256 hash
4. Convert to base32
5. Return prefix

Failure modes:
======================

[Polysemy](https://en.wikipedia.org/wiki/Polysemy):
----------------------

Ambiguity in meaning.  Single GID is assigned to multiple _different_ records.

### Condition (Collision)
`GID( John Doe, 1970 ) = GID( Jane Door, 1950 )`

### Detection

This is unlikely to happen, given the hashing algorithms.

### Mitigation

Can this be solved with a unique record number as well?

[Synonymy](https://en.wikipedia.org/wiki/Synonym_ring):
----------------------

Ambiguity in name.  Multiple different GIDs are assigned to the _same_ record.

### Condition
`GID( John Doe, 1970 ) != GID( Jonathan Doe, 1970 ) != GID( John Doe, 1970-01-01 )`

### Detection

### Mitigation

Accept a known unique record (SSN, MRN) and associate that hash with the GID.  Each GID can be followed by the prefix of the hash of one or more check-keys.

```
GID( John Doe, 1970 ) = GID( John Doe, 1970, 123-45-6789, ABC ) = GID( Jonathan Doe, 1970, 123-45-6789)
            ABC       =                     ABC-XYZ-123         =                    DEF-XYZ
```

Then a secondary function can identify the preferred GID for a check-key.

`PGID( DEF-XYZ, ref ) = ABC`

This has to be stored in a central reference database formatted as a semantic ring definition:

```yaml
ABC: 
  aliases: [DEF]
  check-keys: [XYZ, 123]
...
```


