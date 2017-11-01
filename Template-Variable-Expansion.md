## Template String Expansion

`ruby-awstools` is heavily template based, reading in YAML data structures
which get processed and used in AWS method calls. This guide documents how
values are expanded:

* **${&var}** - retrieve a top-level value from cloudconfig.yaml, for site-wide values
* **${@param(|defaultvalue)}** - use the value of a parameter, or the default value if the
  parameter isn't set
* **${=Template(:child):Output(|defaultvalue)}** - retrieve an output from a previously-created
  cloudformation template, or use the default value if the lookup fails
* **${%item:key(|defaultvalue)}** - Look up the attribute <key> for <item> in the configured
  ConfigDB (AWS SimpleDB) from the cloud config. Mostly useful for retrieving
  AMI ids stored with the `sdb` tool

## Default Values

When expanding API templates, the following default values have special meaning:
* **\<DELETE\>** - delete this key if no value found
* **\<REQUIRED\>** - throw an exception if no value found

TODO: clean up content below transplanted from README.md
## Data Element Expansion

After parsing the YAML into a data structure, `ruby-awstools` walks the
tree and looks for right-hand-side string elements of the form `$var`/`$@param`.
This allows you to replace array elements and hash values with arbitrarily
complex data structures from the cloud config file or generated parameter
structures; e.g. an array of hashes. As with other vars, \[key\]([subkey])...`
can be used to index into a structure.

* $var - look up data structure in the cloud config file.
* $@param - look up complex parameter; this must be created and set by the
  tool and is only for special cases such as TXT records, where the string
  value must be split into an array of 255-char substrings.
* $%item:key - look up value(s) from a SimpleDB domain, defaulting to the
  value of ConfigDB in the cloud config file.