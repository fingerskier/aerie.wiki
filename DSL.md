#DSL

###Domain Specific Language

The goal here is to create a data transformation language which is a mixture of strings and javascript:

```aerie`set thing ${val}````

```aerie`get thing`.transform(settings)```



### Test Implementation:
```
handler`path`

// tag returns a function with .valueOf set to ...
handler`path`.value  // simple property set

handler`path`.value = X  // return a Proxy and override 'set'

handler`path`(transform)

handler`path`(transform).value
```

### How:
Template literal tags

DB = function() { return 123 }
DB.valueOf = function() { return 789 }
