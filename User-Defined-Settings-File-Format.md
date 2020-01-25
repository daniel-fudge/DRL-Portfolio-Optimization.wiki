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
The used may use either format.  Also note indentations must be made with spaces not tabs and in the setting definitions below lists are simply denoted `[]`.

```YAML
tickers: []  List of tickers that defines the asset universe.

```