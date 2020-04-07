# Summary
Has just one function that parses a CSV file. 

The code used is from [here](https://github.com/PrinzEugn/UnityScatterplot/blob/master/Assets/CSVReader.cs), and was written by [Teemu Ikonen](https://bravenewmethod.com/about/).

# List of Functions
[Public Global Variables](#publicglobalvariables)

[`List<Dictionary<string, object>> Read(string file)`](#read)

# Public Global Variables <a name = "publicglobalvariables">
### `string SPLIT_RE`
Definition of the delimeters via regular expressions. 

### `string LINE_SPLIT_RE`
Definition of line delimiters via regular expressions.

### `char[] TRIM_CHARS`
For trimming characters in every line.

# `List<Dictionary<string, object>> Read(string file)` <a name = "read">
Parses the CSV file into a `List` of `Dictionary`s of `object`s. Converts values into `int`s or `float`s where possible.

## Params
| Name | Type | Description | 
| --- | --- | --- |
| `file` | `string` | The name of the file to read. Does not include ".csv". |

## Returns
| Name | Type | Description | 
| --- | --- | --- |
| `list` | `List<Dictionary<string, object>>` | The list containing parsed elements of the CSV file. Each list entry is a line in the file. Each dictionary entry is a element on the line. The keys for all the dictionaries are the first line of the file. |

## Calls
None

## Called By
* [`BodyPlotter.makePlanets()`](BodyPlotter.cs#makePlanets)
* [`BodyPlotter.makeMeteoroids()`](BodyPlotter.cs#makeMeteoroids)