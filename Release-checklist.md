## New checklist for automated releases
- Check [project](https://github.com/orgs/dfhack/projects) for remaining issues/PRs
- Check version info (and prerelease flag) in `CMakeLists.txt`
- Make sure all submodules correspond to their latest public commits (in the repos in `.gitmodules`)
  - Make sure these are all **committed** in the DFHack repo
- Update changelog.txt in each submodule (scripts and df-structures)
- Tag and push submodules
- Make sure everything compiles
- Update versions:
  - CMakeLists.txt
  - changelog.txt
- Test clean installation
  - Test world generation, embark, saving, loading, saving
  - Make sure DF quits from the main menu normally
  - Run `devel/check-release`
- Publish release notes when ready
- Release!

## For people making new releases
- Check milestone for remaining issues/PRs
- Disable development stuff (`BUILD_DEVEL=OFF`)
- Disable dev plugins (`BUILD_DEV_PLUGINS=OFF`)
- Enable Stonesense (`BUILD_STONESENSE=ON`)
- Enable docs (`BUILD_DOCS=ON`)
- Check version info (and prerelease flag) in `CMakeLists.txt`
- Disable any custom things (check `plugins/CMakeLists.custom.txt`)
- Make sure all submodules correspond to their latest public commits (in the repos in `.gitmodules`)
  - Make sure these are all **committed** in the DFHack repo
- Make sure everything compiles
  - Check [travis build](https://travis-ci.org/DFHack/dfhack)
- Update versions:
  - CMakeLists.txt
  - changelog.txt
- Test clean installation
  - Test world generation, embark, saving, loading, saving
  - Make sure DF quits from the main menu normally
  - Run `devel/check-release`
- `make package`
- Tag/push release
- Write release notes, save as draft
- Upload binaries
- Push to master
- Release!
- Add "future" section to changelog.txt

## For people providing builds of new releases
- Use the same CMake settings as above
- Run `devel/check-release` in DF