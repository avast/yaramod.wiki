Python bindings provide easy and comfortable way how to use `yaramod` in your Python scripts. You should be able to do most of the things that are available in C++ but you can run into few limitations of these bindings.

`yaramod` python bindings follow the same principles as C++ interface so you should first read about [parsing](https://github.com/avast-tl/yaramod/wiki/Parsing-YARA-files) and [construction](https://github.com/avast-tl/yaramod/wiki/Constructing-YARA-files) of YARA rules.

## General information

* Names of classes are the same as in C++.
* Methods use `snake_case` instead of `camelCase`.
* Usually method which begin with `get`, `set` and `is` are transformed into class properties.
* Nested enums are no longer nested but they are still prefixed with the parent name (`Rule::Modifier` is `RuleModifier` in Python).
* Enums which contain value `None` are replaced with value `Empty` to prevent name clash with python keyword.
* Modifying lists or dictionaries returned by methods/properties do not directly modify the contents of object which it comes from. Use dedicated methods for it.
* Methods which expect `std::vector` as parameter can be given `list` object in Python.

## Bindings tables

### Parser bindings

#### YaraFile
| C++           | Python        | 
| ------------- | ------------- |
| `YaraFile::getText()`      | `YaraFile.text` |
| `YaraFile::getRules()`      | `YaraFile.rules`      |
| `YaraFile::getImports()` | `YaraFile.imports`     |
| `YaraFile::findSymbol()` | `YaraFile.find_symbol()`     |
| `YaraFile::insertRule()` | `YaraFile.insert_rule()`     |
| `YaraFile::removeImports()` | `YaraFile.remove_imports()`     |

#### Rule
| C++           | Python        |
| ------------- | ------------- |
| `Rule::getText()`      | `Rule.text` |
| `Rule::getName()`      | `Rule.name`      |
| `Rule::getMetas()`     | `Rule.metas`     |
| `Rule::getStrings()`   | `Rule.strings`     |
| `Rule::getTags()`      | `Rule.tags`     |
| `Rule::getModifier()` | `Rule.modifier`     |
| `Rule::isPrivate()` | `Rule.is_private`     |
| `Rule::isGlobal()` | `Rule.is_global`     |
| `Rule::getLocation()` | `Rule.location`     |
| `Rule::getSymbol()` | `Rule.symbol`     |
| `Rule::getCondition()` | `Rule.condition`     |
| `Rule::setCondition()` | `Rule.condition`     |
| `Rule::removeString()` | `Rule.remove_string()`     |

#### Rule::Location
| C++           | Python        |
| ------------- | ------------- |
| `Rule::Location::filePath`      | `RuleLocation.file_path` |
| `Rule::Location::lineNumber`      | `RuleLocation.line_number`      |


#### Module
| C++           | Python        |
| ------------- | ------------- |
| `Module::getName()`      | `Module.name` |


#### String
| C++           | Python        |
| ------------- | ------------- |
| `String::getText()`      | `String.text` |
| `String::getPureText()`      | `String.pure_text`      |
| `String::getType()`     | `String.type`     |
| `String::getIdentifier()`   | `String.identifier`     |
| `String::isPlain()`      | `String.is_plain`     |
| `String::isHex()` | `String.is_hex`     |
| `String::isRegexp()` | `String.is_regexp`     |
| `String::isAscii()` | `String.is_ascii`     |
| `String::isWide()` | `String.is_wide`     |
| `String::isFullword()` | `String.is_fullword`     |
| `String::isNocase()` | `String.is_nocase`     |
| `String::getModifiersText()` | `String.modifiers_text`     |