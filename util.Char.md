This is an enumeration of characters which can not be saved within `.m` files, but can be displayed in the console. 

### usage example
``` matlab
str = "test" + util.Char.DOWNWARDS_ARROW_WITH_CORNER_LEFTWARDS.char() + "hallo!";

str = 
    "test↵hallo!"
```