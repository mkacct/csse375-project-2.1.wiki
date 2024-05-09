These are global configuration properties used by the check runner.

| Name                 | Type      | Description                                                                                                                                                           |
|----------------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skipUnmarkedChecks` | `boolean` | If true, all checks only run if they are explicitly enabled. Otherwise, most checks (those that are not disabled by default) run unless they are explicitly disabled. |
| `enable_<CHECK>`     | `boolean` | Whether to run &lt;CHECK&gt; (where &lt;CHECK&gt; is the name of a check).                                                                                            |

For configuration properties used by specific checks or features, find the check or feature you're looking for in the Pages list in this wiki's sidebar.