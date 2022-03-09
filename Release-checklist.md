# Checklist for automated releases
1. Triage remaining issues/PRs in [release project](https://github.com/orgs/dfhack/projects)
    - It's best to not merge anything risky just before release. There's always the next release.
1. In your local clone of the `DFHack/develop` branch, make sure your checkout and all submodules (listed in `.gitmodules`) are up to date with their latest public commits and have no uncommitted/unpushed local changes.
1. Update version string in [`CMakeLists.txt`](https://github.com/DFHack/dfhack/blob/develop/CMakeLists.txt#L193) and ensure the prerelease flag is set appropriately (false for stable releases)
1. Replace "Future" with version number and alphabetize and clean up entries for
    - `changelog.txt`
    - `scripts/changelog.txt`
    - `library/xml/changelog.txt`
1. Add new "Future" section to all `changelog.txt`s
    - pre-populate with category headers (e.g. "Fixes", "Misc Improvements", etc.). This helps prevent merge conflicts for the first few PRs after the release.
1. Commit changes to submodules
1. Tag and push submodules (e.g. `git tag -a 0.47.05-r4 -m 'Bump to 0.47.05-r4'; git push --tags origin master`)
    - `scripts`
    - `library/xml`
    - `plugins/stonesense` (if any changes since last tag)
1. Make sure everything compiles locally, including docs. Ensure BUILD_TESTS is ON.
    - On the title screen, run `test` (no arguments means all tests in all modes, including `fortress` mode)
1. Commit and push changes to `develop`
    - Ensure that any updates you pushed to submodules are tracked in the latest commit to `DFHack/develop`
1. Tag and push `dfhack`: `git tag -a 0.47.05-r4 -m 'Bump to 0.47.05-r4'; git push --tags origin develop`
    - This will trigger a release pipeline on the [buildmaster](https://buildmaster.lubar.me/releases?ApplicationId=3&Pipeline=dfhack-raft%3A%3ADFHack)
1. While you're waiting for the release binaries to build, create a new release on GitHub.
    - Run `python docs/gen_changelog.py -a` to generate the combined changelog
    - Copy `docs/_changelogs/$RELEASE-github.txt` into the release notes on GitHub
    - Save as draft
1. Using the release binaries, test a clean installation
    - Test world generation, embark, saving, loading, saving
    - Make sure DF quits from the main menu normally
    - Run `devel/check-release`
1. Attach binaries (download them from the buildmaster and upload them to the GitHub release) and publish!
1. Push develop to master
    - `git push origin develop:master` is one way
    - this may require temporarily adjusting branch protection rules
1. Create project for next release
    - Copy automation settings from previous release
    - Move any remaining To Do or In Progress items from last release project to next release project
    - Close project for last release
1. Announce new version in forum thread
    - Update latest version text and link in first post
    - Run `gen_changelog.py -a` to dump the changelogs to a text file if you need it for the post