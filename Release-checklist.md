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
    - This will trigger a release pipeline on the [buildmaster](https://buildmaster.lubar.me/releases?ApplicationId=3&Pipeline=dfhack-raft%3A%3ADFHack) that will build the release binaries, create a draft release on GitHub, populate the release notes, and attach the binaries to the release.
1. Using the release binaries, sanity check with a clean installation
    - Test world generation, embark, saving, loading, saving
    - Make sure DF quits from the main menu normally
    - Run `devel/check-release`
1. Promote the pipeline on buildmaster to Publish
    - NOTE: there is currently a bug in the release pipeline that causes it to hang forever on the "Test" step. Until this is fixed, the DF process needs to be manually killed on the build server for the pipeline to continue. Ping BenLubar for this manual action.
1. Push develop to master (`git push origin develop:master`)
1. Create a project on GitHub in the DFHack org for the next release
    - Copy automation settings from previous release
    - Move any remaining To Do or In Progress items from last release project to next release project
    - Close project for last release
1. Send out release announcements
    - Announce new version in forum thread ([example](http://www.bay12forums.com/smf/index.php?topic=164123.msg8310444#msg8310444))
    - Update latest version text and link in [first post](http://www.bay12forums.com/smf/index.php?topic=164123.msg7453045#msg7453045)
    - Announce new version in r/dwarffortress ([example](https://www.reddit.com/r/dwarffortress/comments/phxtkc/dfhack_04705r3_released/))
      - Run `python docs/gen_changelog.py -a` and get the text from `docs/_changelogs/$RELEASE-reddit.txt`