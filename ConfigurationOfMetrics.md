## Idea
[#1](/guss77/cloudscopes/issues/1) suggests easier configuration by multiple config files in one directory.

Currently the configuration may consist of several files but these have to be specified as command line arguments.
Alternatively one can put the configuration via `STDIN`.

I propose the following:

The configuration of metrics should be possible per several files in a configured directory.
The restriction to metrics is due to the fact that id doesn't make sense to spread system wide settings over multiple files.
Also the merging should be done on the name-space level. Thus it won't be possible to remove configured metrics from other files but to extend the name-space.


## Example

metrics1.yaml
```yaml
System:
  - name: Memory Usage
    …
  - name: Disk Usage
    …
```

metrics2.yaml
```yaml
System:
  - name: Pending IO
    …

Queues:
  - name: Pending Resque Items
    …
```

This should result in the following metrics:
* System
  * Memory Usage
  * Disk Usage
  * Pending IO
* Queues
  * Pending Resque Items


## Additional

The configuration key for the metrics configuration directory should not be `configdir` since this is unspecific. I propose `metric_definition_dir`.
Also the default configuration should be split up into the system and the metrics part, putting the metrics part into the `metric_definition_dir`.

To ensure uniqueness of metric names within a name-space I propose to move the configuration from an array to a hash:
```yaml
System:
  - name: Memory Usage
    unit: Count
    value: …
```
would become
```yaml
System:
  Memory Usage:
    unit: Count
    value: …
```