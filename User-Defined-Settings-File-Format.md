This conforms to the YAML v1.2 [specification](https://yaml.org/spec/1.2/spec.html).  

Some the standard usages are lists that may be defined with square brackets or indented lists as shown below.
```YAML
  list_name: [value1, value2, value3]
```
or 
```YAML
list_name: 
  - value1
  - value2
  - value3
```
The used may use either format but `[]` is used in the setting definitions below.  Note indentations must be made with spaces not tabs.  The number of spaces isn't important as long as it is consistent within a block. 

```YAML
tickers: []  List of tickers that defines the asset universe.

```