# dummy.aur.package-git

Dummy VCS package used to exercise the [aur-workflow](https://github.com/its-me/aur-workflow) CI/publish pipeline.

It tracks git commits of [dummy.releases](https://github.com/its-me/dummy.releases): `pkgver` is derived from `git describe` on the latest commit.

This package is for testing only and is not published to AUR.

## Build

```
makepkg -si
```

## License

[MIT](LICENSE)
