# Jails

## Manifest support
This page describes keys within a [manifest](terminology#manifest) that pertain to FreeBSD jails. The keys can be at one of two scopes:

* Global, i.e. top-level keys
* Jail scope, i.e. keys within a 'Jail' dictionary

### Global scope

The following keys are defined at top-scope within the manifest:

| Key        | Datatype | Default | Description    |
| ------------- |:-------------:|:-----:|------|
| Transient     | Boolean | False | If true, the jail will be destroyed when the job is terminated |
| ChrootDirectory   | Pathname | none | If the Jail key is present, the value of ChrootDirectory is used for the root directory of the jail.  |

### Jail scope

The following keys are defined with the scope of a top-level **Jail** key that is a dictionary.

| Key        | Datatype | Default | Description    |
| ------------- |:-------------:|-----|------|
| Hostname | String | Shortened version of the [label](terminology#label) | The hostname of the jail |

## Example

The following is an example of a manifest that constructs a jail to run a "hello world" process.
```
{
"Label": "hello.world",
"ChrootDirectory": "/jail/hello_world",
"Jail": {
  "Hostname": "hello-world",
  },
}
```