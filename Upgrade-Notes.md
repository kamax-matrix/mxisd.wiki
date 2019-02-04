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
- 3PID sessions have been revamped (See [#93](https://github.com/kamax-matrix/mxisd/issues/93)), including their config.
- 3PID views have been equally revamped. There are no longer `local`, `localRemote` and `remote` views. `local` configuration namespace has been kept for backward compatibility but the two others do not do anything anymore.

To migrate your configuration, edit your configuration so:
### Step 1
Any key which is not itself a value (like a 3PID type) and is made of `.` is turned into proper YAML.

Example:
```yaml
my.config.item: 'value'
```
will become:
```yaml
my:
  config:
    item: 'value'
```

Configuration keys needs to be properly grouped as well. The following is invalid:
```yaml
my:
  config:
    item1: 'value1'
my:
  config:
    item2: 'value2
```
Instead, use:
```yaml
my:
  config:
    item1: 'value1'
    item2: 'value2
```

### Step 2
Placeholders now needs to be set to their intended value.

Example:
```yaml
matrix:
  domain: 'example.org'
server:
  name: "${matrix.domain}"
```
becomes:
```yaml
matrix:
  domain: 'example.org'
server:
  name: 'example.org'
```

### Step 3
Move anything under `view.session.local` up one level to `view.session`

Example:
```yaml
view:
  session:
    local:
      onTokenSubmit:
        success: '/path/to/session/local/tokenSubmitSuccess-page.html'
        failure: '/path/to/session/local/tokenSubmitFailure-page.html'
```
becomes:
```yaml
view:
  session:
    onTokenSubmit:
      success: '/path/to/session/local/tokenSubmitSuccess-page.html'
      failure: '/path/to/session/local/tokenSubmitFailure-page.html'
```