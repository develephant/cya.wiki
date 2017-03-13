# Overrides

You can override any of the keys from the command line or __package.json__.

## CLI

## `-a` `--author`

Set a custom `author` key.

```
cya -a 'Mystery Person'
```

## `-d` `--description`

Set a custom `description` key.

## `-y` `--year`

Set a custom `year` key for the copyright.

## `-p` `--program`

Set a custom `program` key.

## `-l` `--license`

Override the __package.json__ license SPDX.

```
cya -l Apache-2.0
```

## package.json

You can also, as a final option, put a `cya` object key in your __package.json__ and run `cya`:

```
...

"cya": {
  "author": "The copyright holder",
  "description: "An old program.",
  "year": "2014",
  "program": "MyProgram"
},

...
```

> CLI arguments will override any __package.json__ keys.

^_^