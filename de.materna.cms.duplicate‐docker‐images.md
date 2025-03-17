This plugin allows duplication of docker images into different registries.

It configures tasks for pulling the source image, re-tagging the image with different names and then pushing the "copied" images.

## Configuration

The plugin can be configured through the `duplicateDockerImages` extension:

```gradle
duplicateDockerImages {
    version = "1.0.0"  // Defaults to `project.version`
    sourceRegistry = "artifact1.example.com"
    imageNames = ["foo/bar", "foo/baz"]
    targetRegistries = ["artifact2.example.com", "artifact3.example.com"]
}

```