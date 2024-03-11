# Usage

`<command to run LinterProject> <classdir> [<config>]`

* `<command to run LinterProject>`: The call to `java` to run the `presentation.Main` class
* `<classdir>`: Path to the directory containing the `.class` files to be linted
* `[<config>]`: Optional path to a JSON configuration file

## Check runner configuration

These are global configuration properties used by the check runner.

| Name                 | Type      | Description                                                                                                                                                           |
|----------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skipUnmarkedChecks` | `boolean` | If true, all checks only run if they are explicitly enabled. Otherwise, most checks (those that are not disabled by default) run unless they are explicitly disabled. |
| `enable_<CHECK>`     | `boolean` | Whether to run &lt;CHECK&gt; (where &lt;CHECK&gt; is the name of a check).                                                                                            |