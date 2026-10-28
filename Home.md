msi-builder builds Windows Installer (MSI) packages from a single YAML file. It is
written in pure Go without cgo, so the same binary builds packages on Linux,
macOS and Windows, for example in a CI job next to the rest of your release.

> [!NOTE]
> msi-builder is under active development. The YAML schema is defined, the MSI
> writer and the command line tool are in progress.

## Where to start

- [Getting Started](Getting%20Started) builds, signs and verifies a first
  package.
- [Installation](Installation) lists the release binaries, `go install` and
  the container image.

## Reference

- [YAML Schema](YAML%20Schema) describes every section, default and
  validation rule of the configuration file.
- [Command Line](Command%20Line) lists every command and flag.
- [Signing](Signing) covers Authenticode signatures with PFX or PEM keys.
- [Go API](Go%20API) builds packages from Go code without a YAML file.

## Background

- [MSI Specification](MSI%20Specification) describes the format msi-builder writes.
- [Windows Test Results](Windows%20Test%20Results) records what Windows
  accepted and rejected in the validation runs.
- [Architecture](Architecture) explains how the writer is built.
