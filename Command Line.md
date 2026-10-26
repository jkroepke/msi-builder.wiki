Build Windows Installer (MSI) packages from a YAML file

go-msi builds Windows Installer (MSI) packages from a single YAML file,
signs them with Authenticode and inspects existing packages. It is pure Go
and builds the same packages on Linux, macOS and Windows.

## Usage

```text
go-msi [command]
```

## Flags

```text
  -h, --help      help for go-msi
      --version   print the version
```

## See also

- [`go-msi build`](Command%20build): Build a package from a YAML file
- [`go-msi completion`](Command%20completion): Print a shell completion script
- [`go-msi inspect`](Command%20inspect): Print the tables, streams and summary of a package
- [`go-msi sign`](Command%20sign): Add an Authenticode signature to a package
- [`go-msi validate`](Command%20validate): Check a YAML file without building a package
- [`go-msi verify`](Command%20verify): Check the Authenticode signature of a package
- [`go-msi version`](Command%20version): Print the version
