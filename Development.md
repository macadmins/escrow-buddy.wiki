## Building from source

**NOTE**: Unless you wish to make customizations (e.g. using your own signing certificate, modifying the name, or changing the bundle identifier) you do _not_ need to build Escrow Buddy from its source code. Use the [latest release](https://github.com/macadmins/escrow-buddy/releases/latest) on GitHub for simplest deployment.

If you do wish to build from source, you'll need Xcode installed. Follow these steps:

1. Run the build and packaging script:

        ./scripts/build_and_pkg.sh

1. Sign and [notarize](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution) the resulting package. (Requires an Apple developer account.)

## GitHub Actions

TODO
