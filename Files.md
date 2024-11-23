## Overview
An EBSL file usually looks something like this:
```
hello=world
bottle=green,blue,white
os=darwin
```

> [!Important]
> **Make sure your EBSL files follow the `key=value1,value2` format**\
> Make sure not to have spaces surrounding the equals sign or commas.
>
> **Do:**
> ```
> blanket=fluffy,warm
> ```
> 
> **Don't:**
> ```
> blanket = fluffy, warm
> ```
> If the format is not followed, EBSL will return extra spaces in between values.