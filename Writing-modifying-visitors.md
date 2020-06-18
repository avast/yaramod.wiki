# Writing modifying visitors

## Modifying metas
In yaramod, we are able to modify existing yara-rules through many methods. For example, we can add new metas with method `Rule::addMeta(const std::string& name, const Literal& value)` which inserts a new meta into the TokenStream. This method can be used through python as `add_meta` as follows:

```
yara_file = yaramod.Yaramod().parse_string(
'''
rule rule_with_added_metas {
	condition:
		true
}'''
)

rule = yara_file.rules[0]
rule.add_meta('int_meta', yaramod.Literal(42))
rule.add_meta('bool_meta', yaramod.Literal(False))
```
This will add both `meta` and `:` tokens and create two metas and the formatted text will look as follows:
```
rule rule_with_added_metas
{
	meta:
		int_meta = 42
		bool_meta = false
	condition:
		true
}
```

We can also modify existing metas using python bindings `Rule::get_meta_with_name` and `Meta::value`. The following code will change the integer value `42` of `int_meta` into string `forty two`:
```
meta = rule.get_meta_with_name('int_meta')
meta.value = yaramod.Literal('forty two')
```
With the following result:
```
rule rule_with_added_metas
{
	meta:
		int_meta = "forty two"
		bool_meta = false
	condition:
		true
}
```
## Altering strings

TODO: ...

## Modifying rule conditions
Let us now demonstrate how to alter conditions of yara-rules. Yaramod provides two kinds of Visitors enabling the user to observe or modify existing Expressions. This page is about more interesting modifying Visitors: