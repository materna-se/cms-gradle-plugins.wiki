# `de.materna.cms.component-bundle`

This plugin can be used to bundle multiple components into one component-bundle which can then be published.

The common use-case is to publish one component-bundle per customer for easier distribution.

For simple projects, the Gradle root-project could be the component-bundle while the sub-projects are the individual components.

## Example

```gradle
plugins {
    id "de.materna.cms.component-bundle" version "<version>"
}

dependencies {
    cmsComponent project(":site")
    cmsComponent project(":indexer")
}

```