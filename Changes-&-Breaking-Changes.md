Make sure to take a look and feel free to open an issue if you don't agree with the change.

### v8.0.0 (preview)
* Dropped support for netstandard. All the target frameworks are now "net8.0".

### v7.1.5
* [NotMapped] won't be handled anymore. Please replace it by [MapIgnore]. Also .NotMapped() fluent extension was changed to .Ignore().
