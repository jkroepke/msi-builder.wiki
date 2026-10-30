**YAML in, MSI out.** msi-builder turns one short YAML file into a Windows
Installer (MSI) package: write down what to install, run one command, ship the
`.msi`. There is no XML to write and no Windows machine needed to build on.

msi-builder is a single, self-contained binary, so the same command builds the
package on Linux, macOS and Windows, for example in a CI job next to the rest
of your release.

> [!NOTE]
> msi-builder is under active development and has not reached 1.0 yet, so the
> YAML schema can still change between releases.

## Where to start

- [Getting Started](Getting%20Started) builds, signs and verifies a first
  package.
- [Installation](Installation) lists the release binaries, `go install` and
  the container image.
- [End User Guide](End%20User%20Guide) shows the people who install your
  package how to install, upgrade and remove it, silently too.
- [Migrating from WiX](Migrating%20from%20WiX) turns a `.wxs` file into an
  `msi.yaml` file, element by element.

## Reference

- [YAML Schema](YAML%20Schema) shows the configuration file with a recipe
  for each common task: services, shortcuts, `PATH`, firewall rules, the
  setup wizard and more.
- [Command Line](Command%20Line) lists every command and flag.
- [Signing](Signing) covers Authenticode signatures with PFX or PEM keys.
- [Go API](Go%20API) builds packages from Go code without a YAML file.

## Background

- [MSI Specification](MSI%20Specification) describes the format msi-builder writes.
- [Windows Test Results](Windows%20Test%20Results) records what Windows
  accepted and rejected in the validation runs.
- [YAML Schema Design](YAML%20Schema%20Design) describes every key, default
  and validation rule, and the Windows test results behind them.
- [Architecture](Architecture) explains how the writer is built.
