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

## Properties

1. Properties are declared in the *DefaultProperties* dictionary in the manifest.
1. Properties are user-defined and have no meaning to launchd, with the exception of properties that start with __launchd.
1. Properties are stored in a form that allows event-driven waiting using kevent() or epoll() or similar.

## Events

1. Events are simply changes in property files that can be detected by clients who monitor the filesystem.
1. No direct coordination between launchd and event waiters is performed.

## Conditions

1. Jobs may specify *conditions* that affect when the job is started or stopped.
1. A condition takes the form of:
 ```
 property operator value
 ```
1. Operators include the equality (==) and inequality (!=) operations.
1. Multiple conditions may be joined in an expression using && or || operators. Example:
```
foo == "bar" && baz != "bam"
```