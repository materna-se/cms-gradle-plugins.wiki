This plugin can be used to create a zip-archive containing a maven repository structure of all of the projects publications, which then in turn can be published.

The plugin creates a new publishing repository `localTemp` to which all MavenPublications will be published.
This folder is then archived by the `mavenRepoZip`-task which feeds into the `mavenRepo` MavenPublication which in turn can be published.