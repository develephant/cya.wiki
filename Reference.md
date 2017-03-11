# `cya`

_Pretty markdown license generation from your package.json_

## How It Works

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


## Detailed Usage

## Contributing

&copy; 2017 develephant

