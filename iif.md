Simple function to create one line if statements.

### usage example
Typically you would write something like this:

``` Matlab
  if foo == bar
     var = "something";
  else
     var = "something else";
  end
```

`iif` shortens it to:
``` Matlab
  var = iif(foo == bar, "something", "something else");
```