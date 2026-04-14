Welcome to the NoisePlayer wiki!

# How to prepare a release

## Update the version in source code

1. Update `FileVersion`, `Version` and `ApplicationVersion` properties in [src/Directory.Build.props](https://github.com/huguesv/NoisePlayer/blob/main/src/Directory.Build.props).

## Create the release

1. Click [here](https://github.com/huguesv/NoisePlayer/releases/new) to create a new release.

1. Click **Choose tag** dropdown, and enter the version in format `vx.y`, ex: `v0.1`.

1. Enter the release title, ex: `v0.1`.

1. Enter a description.

1. Check **Set as a pre-release** as appropriate.

1. Click **Publish release**.

Publishing the release will trigger the [Publish](https://github.com/huguesv/NoisePlayer/actions/workflows/upload-release-assets.yml) GitHub action. This builds the binaries for all supported platforms. When all the binaries are done building, it adds them to the assets of the release.
