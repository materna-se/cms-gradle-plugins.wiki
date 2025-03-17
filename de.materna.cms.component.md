# `de.materna.cms.component`

This is the most important plugin for building cms components.

It can be used in conjunction with Gradles `application` or `war` plugin.
It also reacts to and configures other third party plugins like `org.springframework.boot`, `com.google.cloud.tools.jib` or `org.cyclonedx.bom`.

The packaging is based on Gradles `distribution` plugin.

## Configuration

The plugin adds the `cmsComponent` extension to the project, which can be configured as follows:

```gradle
cmsComponent {
    name = "site" // Defaults to `base.archivesName`
    overlay = true // Whether this project defines a new component (false) or is an overlay for an existing component (true)
}
```

## Tasks

The plugin adds the following tasks to the project.

### `installFullDist`

Variant of Gradles `installDist` which builds a `full`-distribution with all `cmsComponent`-dependencies included.
Usefull for overlay projects. For non-overlay projects which do not depend on other components, this is equivalent to `installDist`

### `cmsRunFull` and `cmsRunFullJava`

Installs and executes the `full`-distribution. `cmsRunFull` is an `Exec` tasks which just executes `bin/<name>`, `cmsRunFullJava` is an `JavaExec` task for java-based components which offers more configuration-options and enables debugging.

## Publishing and Dependencies

The plugin adds the `cmsComponent` configuration which can be used to declare dependencies on other components.
It also adds the sofware-component `cmsComponent` for publishing. (https://docs.gradle.org/current/userguide/publishing_customization.html#sec:publishing-custom-components)