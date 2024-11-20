## Flags
```
ebsl file=[file] key=[key] amt=[amount|max]
```

|Argument|Purpose|Type|
|--|--|--|
|file|The file to read from|string|
|key|The key in the file whose values to get|string|
|amt|The amount of keys to get|int or `max`|

## Parsing files
Once compiled, you can use the executable `ebsl` to parse files. For example, in the following file, `hello.ebsl`:
```
hello=world
bottle=green,blue,white
os=darwin
```

It could be parsed as follows:
```
./ebsl file=hello.ebsl key=bottle amt=2
```
This would get the first two values of `bottle` (green and blue)\
This can be parsed through on the user-end using a stream editor like [sed](https://www.gnu.org/software/sed/manual/sed.html) or [awk](https://www.gnu.org/software/gawk/manual/gawk.html).

### `amt=max`
This gets the maximum amount of values for the key. To use this, however, the line in the file must end in `,`. For example, in `socks.ebsl`:
```
socks=puma,nike,adidas,
```

Then,
```console
./ebsl file=socks.ebsl key=socks amt=max
```

would return
```
puma nike adidas
```