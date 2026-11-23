Build Windows Installer (MSI) packages from a YAML file

msi-builder builds Windows Installer (MSI) packages from a single YAML file,
signs them with Authenticode and inspects existing packages. It is pure Go
and builds the same packages on Linux, macOS and Windows.

## Usage

```text
msi-builder [command]
```

## Flags

```text
  -h, --help[=true|false]      help for msi-builder
      --version[=true|false]   print the version
```

## See also

- [`msi-builder build`](Command%20build): Build a package from a YAML file
- [`msi-builder completion`](Command%20completion): Print a shell completion script
- [`msi-builder convert`](Command%20convert): Convert a WiX source file to a YAML file
- [`msi-builder inspect`](Command%20inspect): Print the tables, streams and summary of a package
- [`msi-builder render`](Command%20render): Print the YAML that a file renders to
- [`msi-builder sign`](Command%20sign): Add an Authenticode signature to a package
- [`msi-builder validate`](Command%20validate): Check a YAML file without building a package
- [`msi-builder verify`](Command%20verify): Check the Authenticode signature of a package
- [`msi-builder version`](Command%20version): Print the version
