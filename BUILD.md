# Build reference

This is a reference for the unofficial ZeroOne OS 17 Classic Everpal build, not a verified reproducible build recipe.

1. Initialize and sync the appropriate ZeroOne OS Android 17 source tree using its upstream instructions.
2. Review `local_manifest.xml` against the base manifest. Resolve duplicate project paths and any additional dependencies before copying it into `.repo/local_manifests/`.
3. Run `repo sync`.
4. Follow the ROM's upstream build instructions for the Everpal target.

The exact base manifest revision, build-time source commits, additional patches, build environment and ROM-specific build commands have not been recorded here. The reference manifest tracks branches rather than immutable commits and may not reproduce the published binary.

See [README.md](README.md) for credits and installation instructions.
