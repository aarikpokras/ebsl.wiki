An EBSL file usually looks something like this:
```
hello=world
bottle=green,blue,white,
os=darwin
```

Notice the `,` on line 2. This is required to use the [`max` argument](https://github.com/aarikpokras/ebsl/wiki/CLI#amtmax) on the command line.
<!-- Add link to max arg -->
Anything not in the `= ,` format is considered a comment unless referenced.