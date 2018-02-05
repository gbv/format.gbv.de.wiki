# Field-SubField-Schemas (FSFS)

This file contains description of a JSON format for **schema files of MARC format
and PICA format**. Such schema files define which data fields and subfields exist
with which meaning in a given application of MARC or PICA.
 
## Root elements
    
A schema is a JSON object with optional keys `title`, `url`, and `fields`:

~~~json
{
  "title": "MARC 21 Format for Classification Data",
  "url": "https://www.loc.gov/marc/classification/",
  "fields": { }
}
~~~

## Fields

The `fields` key of a schema is a JSON object with data field numbers as keys
and their specification as value.

* A field number in MARC is either `Leader` or three digits, such as `001` (the field tag).
* A field number in PICA is three digits and an uppercase letter or `@`
  (the field tag), optionally followed by a `/` and two digits (the occurrence).
  
A field specification is a JSON object with keys:

* `label`, a string with the name of a field
* `repeatable`, a boolean value (default: `false`)
* `required`, a boolean value (default: `false`)
* `positions` for leader specification (only allowed at field `Leader`)
* `indicator1` and `indicator2` with indicator specification or `null` (only in MARC)
* `url`, an optional URL linking to documentation
* `tag`, the field tag
* `occurrence`, the field occurrence (only in PICA)
* `pica3`, the corresponding Pica3 number (only in PICA)
* `types` and `categories` ???
* `subfields` with subfield specification (optional)
* `historical-subfields` (rename to deprecated???)
* `modified`, an optional timestamp
    
## Leader specification

*...special format for MARC leader specification...*

## Indicator specification

*...TODO...*

## Subfield specification

Subfields are specified as JSON object with subfield codes as keys and their
individual specification as value. An individual specification is a JSON object
with keys:

* `code`: the subfield code, a single character
* `label`: a string with the name of the subfield
* `repeatable`, a boolean value (default: `false`)
* `required`, a boolean value (default: `false`)
* `order`: an integer to optionally require subfields order. Incomplete orders
  are allowed, e.g. to place some subfields and let the rest unordered
* `pica3`, the corresponding Pica3 sequence (only in PICA)
* `modified`, an optional timestamp

## See Also

<http://pkiraly.github.io/2018/01/28/marc21-in-json/>
