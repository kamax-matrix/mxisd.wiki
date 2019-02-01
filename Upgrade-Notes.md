# Upgrade notes
Unless listed below, it's always safe to upgrade to a release.

## v1.3.0
v1.3.0 is not backward-compatible with any previous version.

The following was changed:
- `application.yaml` is not longer supported as a default configuration filename. `mxisd.yaml` in the current working directory is now used by default
- Spring boot command line options are no longer supported. If you want to specify another configuration filename, use `-c /path/to/whatever/file`
- Removed support for Properties-like configuration
- Removed support for variable substitution with `${...}`
- The structure of the Sendgrid notification handler configuration has been changed to reflect the new unbind protection.

To migrate your configuration, edit your configuration so
- Any key which is not itself a value (like a 3PID type) and is made of `.` is turned into proper YAML.

Example:
```
my.config.item: 'value'
```
will become:
```
my:
  config:
    item: 'value'
```

Configuration keys needs to be properly grouped as well. The following is invalid:
```
my:
  config:
    item1: 'value1'
my:
  config:
    item2: 'value2
```
Instead, use:
```
my:
  config:
    item1: 'value1'
    item2: 'value2
```

- Placeholders now needs to be set to their intended value.

Example:
```
matrix:
  domain: 'example.org'
server:
  name: "${matrix.domain}"
```
becomes:
```
matrix:
  domain: 'example.org'
server:
  name: 'example.org'
```

