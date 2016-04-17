# Terms

<a name="manifest">
**Manifest**
</a>

A manifest is a document that contains all of the information about a [job](#job).

<a name="job">
**Job**
</a>

A job is a set of one or more of the following:
* An executable program
* Context 
* Resource requirements
* Dependencies

All of the properties of a job are described in the [job manifest](#manifest).

**Execution Context**

The execution context refers to changes to the job process that take place after launchd(8) calls fork(2) to create a new process, but prior to calling exec(2) to start the program. Examples include:
* environment variables
* user ID, group ID
* chroot(2) directory
* working directory
* resource limits
* entering a jail(2) jail
* opening file descriptors and setting Capsicum capabilities on the descriptors 
 
**Job scheduler**

A program that manages the lifecyle of one or more jobs. This covers the following things:
1. Loading the job, i.e. parsing a manifest




Test

# Concepts

Relaunchd schedules jobs to run on a single computer. Jobs are described in a manifest. Manifests express resource dependencies and environment settings. Relaunchd configures the execution environment, and resolves resource dependencies. Resources include things like sockets, packages, network interfaces, containers, filesystems, user accounts.

Where possible, relaunchd creates resources on-demand, and automatically destroys resources when the job is completed.

Jobs may be launched immediately, or on demand.

Relaunchd can run alongside an existing service manager, such as rc8 or systemd. A service can be thought of as a perstant job that runs as a daemon and has an interface for run control. 

Terms
