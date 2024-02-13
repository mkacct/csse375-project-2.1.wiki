# Usage

`<command to run LinterProject> <classdir> [<config>]`

## Check runner configuration

| Name                 | Type      | Description                                                                                                    |
|----------------------|-----------|----------------------------------------------------------------------------------------------------------------|
| `skipUnmarkedChecks` | `boolean` | If true, checks not explicitly enabled will be skipped. Otherwise, checks not explicitly disabled will be run. |
| `enable_<CHECK>`     | `boolean` | Whether to run &lt;CHECK&gt; (where &lt;CHECK&gt; is the name of a check).                                     |