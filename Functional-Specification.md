This page tries to capture some ideas for how various components of launchd will function.

## Methods
1. Methods are strings containing sh(1) scripts.
1. Anything following a '--' is passed to the method "as is" by launchadm.
 Example:
 ```
 launchadm com.example.my_job start -- --foo=bar --baz --whatever
 ```
1. The environment is sanitized prior to running the script
1. Specific launchd variables are added to the environment, prefixed by LAUNCHD_. Example:
 ```
 LAUNCHD_JOB_PID=1982
 ```