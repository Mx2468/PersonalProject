# Flag files and readers

The [flag files](../flags/) describe two things:

- `binary_flags.txt` and `domain_flags.json` describe the search space. [`AllTypeFlagsReader`](all_flags_reader.py) combines them for `Flags`.
- `O3_flags.txt` and `o3_domain_flags.json` describe the project's O3 snapshot. [`FlagConfigurationReader`](flag_configuration_reader.py) expands it against the default catalogue, filling omitted binary flags with false and omitted domain flags with their defaults. The CLI validates that map and uses it for the default search seed and reference.

Binary files use one affirmative `-f…` name per line. The reader keeps stripped blank lines, comments, and duplicates as entries. Domain JSON uses a top-level `flags` list. Each record has `flagname`, `domaintype`, and `default`, plus `choices` for a `Choice` domain. The exporter writes a compiler command fragment in a different format.

When changing the catalogue, check the expanded O3 map and the [validator](../core/validation.py). The CLI accepts alternate flag files, but validation and Gaussian setup assume keys from the full catalogue. Duplicate entries can survive in the name list even when they collapse in the domain map.
