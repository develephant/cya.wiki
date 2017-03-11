# How It Works

`cya` looks at the internals of your projects __package.json__ and attempts to derive values needed for the license Markdown templates.

The initial __package.json__ keys are loaded like so:

|Key|Output|
|---|------|
|`author`|Used as the copyright holder|
|`description`|Used for description fields|
|`license`|Used for SPDX template selection|
|`name`|Used for usage and install help|

### Generated Keys

In addition to the keys listed above, the following keys are auto-generated:

|Key|Output|
|---|------|
|`program`|A short package name derived from the package `name` key|
|`year`|Using `new Date()`|

### Special Considerations

#### scope

If the package is "scoped" then the `program` key is the last part of the path:

`@develephant/program -> program`

#### install

If the __package.json__ contains a `bin` key, then the README "install" output will change:

_With `bin` key:_

```
npm i name --global
```

_Without `bin` key:_

```
npm i name --save
```

#### bin

If the __package.json__ contains a `bin` key, then the README "usage" output will change:

_With `bin` key:_

```
program [ARGS]
```

__Without `bin` key:__

```
const program = require('name')
```



&copy; 2017 develephant

