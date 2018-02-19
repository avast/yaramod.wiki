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
* Methods which expect `std::istream` as parameter can be given `str` object in Python.

## Bindings tables

### Parser bindings

| C++           | Python        | 
| ------------- | ------------- |
| `parseFile()`      | `parse_file()` |
| `parseStream()`      | `parse_string()`      |

### Types bindings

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

#### Symbol
| C++           | Python        |
| ------------- | ------------- |
| `Symbol::getName()`      | `Symbol.name` |
| `Symbol::getDataType()`      | `Symbol.data_type`      |
| `Symbol::isValue()`     | `Symbol.is_value`     |
| `Symbol::isArray()`   | `Symbol.is_array`     |
| `Symbol::isDictionary()`      | `Symbol.is_dictionary`     |
| `Symbol::isFunction()` | `Symbol.is_function`     |
| `Symbol::isStructure()` | `Symbol.is_structure`     |

#### StructureSymbol
| C++           | Python        |
| ------------- | ------------- |
| `StructureSymbol::getAttribute()`      | `StructureSymbol.get_attribute()` |

#### Expression
| C++           | Python        |
| ------------- | ------------- |
| `Expression::getText()`      | `Expression.text` |
| `Expression::getText()`      | `Expression.get_text()` |

#### StringAtExpression
| C++           | Python        |
| ------------- | ------------- |
| `StringAtExpression::getAtExpression()`      | `StringAtExpression.at_expr` |

#### StringInRangeExpression
| C++           | Python        |
| ------------- | ------------- |
| `StringInRangeExpression::getRangeExpression()`      | `StringInRangeExpression.range_expr` |

#### StringOffsetExpression
| C++           | Python        |
| ------------- | ------------- |
| `StringOffsetExpression::getIndexExpression()`      | `StringOffsetExpression.index_expr` |

#### StringLengthExpression
| C++           | Python        |
| ------------- | ------------- |
| `StringLengthExpression::getIndexExpression()`      | `StringLengthExpression.index_expr` |

#### UnaryOpExpression
| C++           | Python        |
| ------------- | ------------- |
| `UnaryOpExpression::getOperand()`      | `UnaryOpExpression.operand` |
| `UnaryOpExpression::setOperand()`      | `UnaryOpExpression.operand` |

#### BinaryOpExpression
| C++           | Python        |
| ------------- | ------------- |
| `BinaryOpExpression::getLeftOperand()`      | `BinaryOpExpression.left_operand` |
| `BinaryOpExpression::setLeftOperand()`      | `BinaryOpExpression.left_operand` |
| `BinaryOpExpression::getRightOperand()`      | `BinaryOpExpression.right_operand` |
| `BinaryOpExpression::setRightOperand()`      | `BinaryOpExpression.right_operand` |

#### SetExpression
| C++           | Python        |
| ------------- | ------------- |
| `SetExpression::getElements()`      | `SetExpression.elements` |
| `SetExpression::setElements()`      | `SetExpression.elements` |

#### RangeExpression
| C++           | Python        |
| ------------- | ------------- |
| `RangeExpression::getLow()`      | `RangeExpression.low` |
| `RangeExpression::getHigh()`      | `RangeExpression.high` |

#### IdExpression
| C++           | Python        |
| ------------- | ------------- |
| `IdExpression::getSymbol()`      | `IdExpression.symbol` |
| `IdExpression::setSymbol()`      | `IdExpression.symbol` |

#### StructAccessExpression
| C++           | Python        |
| ------------- | ------------- |
| `StructAccessExpression::getStructure()`      | `StructAccessExpression.structure` |

#### ArrayAccessExpression
| C++           | Python        |
| ------------- | ------------- |
| `ArrayAccessExpression::getArray()`      | `ArrayAccessExpression.array` |
| `ArrayAccessExpression::getAccessor()`      | `ArrayAccessExpression.acessor` |

#### FunctionCallExpression
| C++           | Python        |
| ------------- | ------------- |
| `FunctionCallExpression::getFunction()`      | `FunctionCallExpression.function` |
| `FunctionCallExpression::getArguments()`      | `FunctionCallExpression.arguments` |
| `FunctionCallExpression::setArguments()`      | `FunctionCallExpression.arguments` |

#### ParenthesesExpression
| C++           | Python        |
| ------------- | ------------- |
| `ParenthesesExpression::getEnclosedExpression()`      | `ParenthesesExpression.enclosed_expr` |
| `ParenthesesExpression::setEnclosedExpression()`      | `ParenthesesExpression.enclosed_expr` |

#### IntFunctionExpression
| C++           | Python        |
| ------------- | ------------- |
| `IntFunctionExpression::getFunction()`      | `IntFunctionExpression.function` |
| `IntFunctionExpression::getArguments()`      | `IntFunctionExpression.arguments` |

#### RegexpExpression
| C++           | Python        |
| ------------- | ------------- |
| `RegexpExpression::getRegexpString()`      | `RegexpExpression.regexp_string` |

### Visitor bindings

Since Python does not support function overloading and library `pybind11` which we used has its limitations too, we applied unconventional measures in order to make the visitor interface work in Python. `visit()` from C++ becomes `visit_XYZ()` where `XYZ` is the name of the type that is being visited (for example `visit_FunctionCallExpression()`). This should keep your Python code as much similar as its C++ counterpart.

This is an example of `FunctionCallDumper` which we introduced in the [parsing of YARA files](https://github.com/avast-tl/yaramod/wiki/Parsing-YARA-files).

```python
class FunctionCallDumper(yaramod.DeepVisitor):
    def visit_FunctionCallExpression(self, expr):
        print('Function call: {}'.format(expr.function.text))
        for arg in expr.arguments:
            arg.accept(self)
```
