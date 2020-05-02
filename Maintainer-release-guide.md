### CMake
Go to `CMakeLists.txt` and `dist/freedesktop/space.fips.Fips.metainfo.xml` to update version.

### Git tag
1. Commit the changes with `git commit -a -v -S`
2. Make signed tag `git tag -s 3.x.x`
3. Push the changes `git push origin --tags`

### Wait for CI
1. Wait for [![Build Status](https://travis-ci.org/matwey/fips3.svg?branch=master)](https://travis-ci.org/matwey/fips3)  and [![Build Status](https://ci.appveyor.com/api/projects/status/github/matwey/fips3?branch=master&svg=true)](https://ci.appveyor.com/project/matwey/fips3)


### Homebrew Caskroom
1. Check no PR is open in [Homebrew Casroom repo](https://github.com/Homebrew/homebrew-cask/pulls?utf8=✓&q=is%3Apr+fips)
2. `cask-repair -v 3.x.x fips`

### Flatpack
1. fork <https://github.com/flathub/space.fips.Fips>
2. update `space.fips.Fips.appdata.xml` and `space.fips.Fips.json`
3. try local build `flatpak install flathub org.kde.Sdk//5.12`, `flatpak-builder ./t space.fips.Fips.json`, `test run flatpak-builder --run ./t/ space.fips.Fips.json fips`
4. Create pull request to `https://github.com/flathub/space.fips.Fips`

### openSUSE
1. `osc branch science fips`
2. `osc co home:matwey:branches:science/fips`
3. Edit version in `_service`
4. Upload new sources `osc service dr`
5. Drop old sources, and stage new for commit `osc ar`
6. Try to rebuild locally `osc build --clean --local`
7. `osc commit`
8. `osc sr --cleanup`

### Fedora
1. ???
2. PROFIT