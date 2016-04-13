# Naming conventions

# Manifests
## Labels
All job labels should use lower-case [reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation).
For example, use 'org.freebsd.nginx' to describe a job for running the NGINX daemon.

The OS vendor may set a default job prefix that is prepended to any job name that is not fully qualified. For example "org.freebsd" would be a default prefix. This allows users to administer jobs using the short name. For example, they can run `launchadm enable nginx` and the default job prefix will be prepended.