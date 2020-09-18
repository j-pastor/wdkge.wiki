WDKGE (Wikidata Knowledge Graph Extractor) is a very simple library written in PHP for the construction of knowledge graphs from the structure of relationships between Wikidata items.

Possibly in the future we will encourage ourselves to write this library in Python ... but for the moment it is what it is.

WDKGE launches the Wikidata exploration process from one or more start items.

The exploration can be expanded by as many levels as desired. However, due to the large amount of data on Wikidata, the volume of information that can be collected can be enormous and in many cases most of it irrelevant depending on the purpose of the exploration process. For this reason, WDKGE allows defining a series of rules in a configuration file. These rules allow you to control the behavior of the scan process.

## Requeriments

WDKGE is PHP library with the following requirements:

* PHP 7.2 or greater.
* php-CURL extension installed.
* php-mbstring (multibyte) extension installed.

## How to use

The library can be referenced by PHP in the usual way using the include or require statements:

`include("wdkge-lib.php");` or `require("wdkge-lib.php");`

The directory where the PHP script that uses the library is located must contain the following sub-directories:

* `conf`: store the configuration files with the exploration rules
* `results`: a writable directory to store the results of the exploration.





