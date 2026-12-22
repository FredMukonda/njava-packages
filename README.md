# NJava packages

The list of packages for [NJava](https://github.com/FredMukonda). NJava reads the file `PACKAGES` here when you
type `available()`, and uses it to find a package when you type `xenoInstall("name")`.

To add a package: put it on GitHub as `njava-NAME` (see any njava-* repository for the layout), then add a block
to `PACKAGES`:

```
Package: NAME
Version: 1.0.0
Title: One line on what it does
Depends: other NJava packages it needs, or nothing
Repository: FredMukonda/njava-NAME
```
