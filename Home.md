# Usage

`<command to run LinterProject> <classdir> [<config>]`

* `<command to run LinterProject>`: The call to `java` to run the `presentation.Main` class
* `<classdir>`: Path to the directory containing the `.class` files to be linted
* `[<config>]`: Optional path to a JSON configuration file

## Check runner configuration

These are global configuration properties used by the check runner.

| Name                 | Type      | Description                                                                                                    |
|----------------------|-----------|----------------------------------------------------------------------------------------------------------------|
| `skipUnmarkedChecks` | `boolean` | If true, checks not explicitly enabled will be skipped. Otherwise, checks not explicitly disabled will be run. |
| `enable_<CHECK>`     | `boolean` | Whether to run &lt;CHECK&gt; (where &lt;CHECK&gt; is the name of a check).                                     |