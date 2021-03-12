## Developer Notes

Interested in contributing? See the [developer notes](Readme_Developer.md) for style guide, organization, etc.

## Building

### Install QT5

```
brew install qt@5
export PATH="/usr/local/opt/qt/bin:$PATH"
brew link -f qt
```

### Clone Repository

```
git clone --recurse-submodules https://github.com/theparanoids/ashirt.git
```

### Build the App

```
qmake -config release
make -j8
macdeployqt ashirt.app -dmg
```

### Bundle License and Readme

```
mkdir dist
cp ashirt.dmg dist/ashirt.dmg
cp LICENSE dist/LICENSE
cp README.md dist/README.md
zip -r ashirt.zip dist/
```