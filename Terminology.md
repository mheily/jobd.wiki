# Terminology

The following terms have specific meanings within Relaunchd.

<a name="manifest">
**Manifest**
</a>

A manifest is a document that contains all of the information about a [job](#job). Typically, manifests are written in [JSON](http://json.org/) format, but other formats are also allowed.

Here is a simple "hello world" manifest for a job:
```
{
    "Label": "hello.world",
    "ProgramArguments": ["/bin/echo", "Hello world!"],
    "StandardOutPath": "/tmp/job.log",
}
```
When this job runs, it will write the words "Hello world!" to a file named */tmp/job.log*

<a name="method">
**Method**
</a>

Jobs can define *methods* in their manifests. A method is a public API for the job, and can be thought of in similar terms to methods in object-oriented programs. 

Here is a simple manifest for a job that runs a daemon and offers a "refresh" method to reload the configuration file:
```
{
    "Label": "com.example.daemon_with_method",
    "ProgramArguments": ["/usr/local/sbin/my-daemon"],
    "Methods": {
        "status": "/bin/sh -c /usr/local/libexec/my-daemon-status",
    },
}
```
This method can be invoked by *launchadm(8)* like this:
```
# launchadm daemon_with_method status
```
The effect of running the above command is that the "status" method will be invoked and displayed on standard output.

For more detail about methods, see the [functional spec](/mheily/relaunchd/wiki/Functional-Specification#methods).

<a name="program">
**Program**
</a>

The *program* is the argument vector that is passed to [execve(2)](https://www.freebsd.org/cgi/man.cgi?query=execve&apropos=0&sektion=0&manpath=FreeBSD+10.3-RELEASE&arch=default&format=html) when a job is launched. Jobs may also define hook scripts that run immediately before or after the program is executed.

Example:
```
["/bin/echo", "Hello world!"]
```

<a name="property">
**Property**
</a>

A manifest may contain one or more *properties* of the job. A property is a simple key/value pair of strings. These properties may be substituted as variables in various places throughout the manifest, and may be retrieved or set by the *launchcfg(1)* command.

Here is a simple "hello world" manifest for a job that exposes a greeting property:
```
{
    "Label": "hello.world",
    "ProgramArguments": ["/bin/echo", "${greeting}"],
    "DefaultProperties": {
         "greeting": "Hello world!",
    },
    "StandardOutPath": "/tmp/hello.log",
}
```
When this job runs, it will write the words "Hello world!" to a file named */tmp/hello.log*

Here is an example of changing the property:
```
launchcfg hello.world set greeting="Hey everybody!"
```
The next time the job runs, it would use the new value of $greeting.

<a name="label">
**Label**
</a>

A *label* uniquely identifies each job that runs under launchd(8). Labels are written using [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation). The label for each job is specified in the job's [manifest](#manifest).

The command line tools allow you to use the shortened form of a label, as long as there are no other jobs with identical shortnames. For example, a job with the RDN of *com.example.foo" could be specified as simply "foo" as long as no other jobs have the same shortname.

<a name="job">
**Job**
</a>

A job is a set of one or more of the following:
* An executable [program](#program),
* The [execution context](#context),
* [Resources](#resources) to be acquired or created when the job runs,
* [Dependencies](#dependencies) that must be satisfied before the job can run.
* [Methods](#method) that provide a public interface for manipulating the job.

All of the properties of a job are described in the [job manifest](#manifest).

<a name="context">
**Execution Context**
</a>

The execution context refers to changes to the child process that take place after launchd(8) calls fork(2) to create a child process, but prior to calling execve(2) to start the [program](#program). Examples include:
* environment variables
* user ID, group ID
* chroot(2) directory
* working directory
* resource limits
* entering a jail(2) jail
* opening file descriptors and setting Capsicum capabilities on the descriptors 

<a name="resources">
**Resources**
</a>

Resources are a generic term for things to be acquired on behalf of the [job](#job). Examples include:
* creating sockets and binding them to ports
* mounting filesystems
* creating network interfaces
* assigning IP addresses to network interfaces
* installing packages
* cloning ZFS datasets
* creating jail(2) jails, chroot(2) jails, or Linux control groups

Where possible, resources are created on-demand when the job is scheduled to run. If the manifests designates the job as [transient](#transient), it's resources will be destroyed when the job terminates; otherwise, the resources will be re-used the next time the job runs.

<a name="service">
**Service**
</a>

A *service* is a type of job that normally:
* runs as a background daemon.
* is launched when the computer boots.
* runs for the entire time the computer is powered on.
* allows the administrator to execute traditional "run control" commands, such as
  * start
  * stop
  * restart
  * reload
  * enable
  * disable

<a name="service-manager">
**Service Manager**
</a>

A *service manager* is a command that allows you to manage [services](#service). The launchadm(8) command is a service manager that controls services that run under launchd(8). Examples of using a service manager include:

1. Enabling a service named 'foo' to start at boot: `launchadm foo enable`
1. Starting a service named 'bar' immediately: `launchadm foo start`
1. Stopping a service named 'baz' immediately: `launchadm foo stop`

<a name="system-manager">
**System Manager**
</a>

A *system manager* is the first process that is created when the system is booted. It is responsible for critical tasks like:
* mounting the root filesystem
* entering single-user mode
* starting the serial console and pseudo-terminals.

A classic example of a system manager is the [init(8)](https://www.freebsd.org/cgi/man.cgi?query=init&apropos=0&sektion=0&manpath=FreeBSD+10.3-RELEASE&arch=default&format=html) program. 

Relaunchd is **not** a system manager, and relies on your operating system vendor to provide the software that boots the computer into a usable state.

<a name="scheduler">
**Job scheduler**
</a>

A job scheduler manages the lifecycle of one or more [jobs](#job). The job lifecycle covers the following things:

1. Loading the job into memory, i.e. parsing the manifest
1. Checking the dependencies to determine when the job can be executed
1. Acquiring resources when the job is ready to run
1. Forking a child process and executing the job's program
1. Waiting for the child process to exit
1. Restarting the child process automatically, if the manifest requires it
1. Maintaining a historical record of the exit status of the job, if desired
1. Unloading the job from memory

Depending on the settings in the [manifest](#manifest), jobs may be launched immediately, or [on-demand](#on-demand) when specific conditions are met.

<a name="on-demand">
**On-Demand Scheduling**
</a>

[Jobs](#job) may be scheduled to run "on-demand" based on one or more conditions, such as:

* periodic interval timers
* calendar scheduling, like cron(8)
* incoming socket connections
* IPC calls
* files being created within a spool directory

<a name="transient">
**Transient Jobs**
</a>

A transient job is a special type of job that has the following characteristics:
* Resources that are acquired or created for the job will be automatically destroyed when the job terminates.
* If the job exits successfully, it will be automatically unloaded from the job scheduler.